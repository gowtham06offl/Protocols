# I2C Master Controller – Verilog RTL Design

## 1. Project Overview

This project focuses on the design and implementation of an **I2C (Inter-Integrated Circuit) Master Controller** using Verilog HDL.

I2C is a synchronous, two-wire serial communication protocol developed by Philips (now NXP). It is commonly used to establish communication between microcontrollers and peripheral devices such as sensors, EEPROMs, OLED displays, and real-time clocks.

The objective of this project is to understand the I2C protocol from the fundamentals and implement a synthesizable RTL design with proper timing control, open-drain signaling, and finite state machine (FSM)-based operation.

### Project Objectives

- Understand the fundamentals of the I2C communication protocol.
- Implement open-drain signaling using Verilog.
- Generate SCL timing using a clock-enable mechanism.
- Design an FSM-based I2C master controller.
- Implement 7-bit slave addressing.
- Support master transmit and receive operations.
- Handle ACK and NACK responses.
- Understand clock stretching and bus synchronization.
- Verify the RTL design using a Verilog testbench.

---

## 2. What is I2C?

I2C stands for **Inter-Integrated Circuit**. It is a synchronous, multi-device communication protocol that uses only two bidirectional wires.

### I2C Bus Signals

| Signal | Full Form | Description |
|---|---|---|
| SDA | Serial Data | Transfers data between master and slave devices. |
| SCL | Serial Clock | Synchronizes data transmission. |

Both SDA and SCL lines use open-drain or open-collector signaling and require external pull-up resistors.

### I2C Architecture

A typical I2C bus consists of one master and multiple slave devices connected through shared SDA and SCL lines.

- **Master:** Initiates communication and generates the clock.
- **Slave:** Responds to the master when its address matches.
- **SDA:** Carries address, data, and acknowledgment bits.
- **SCL:** Provides synchronization for data transfer.

---

## 3. Open-Drain Architecture

I2C uses an open-drain output structure instead of conventional push-pull signaling.

In an open-drain configuration, a device can only pull the bus LOW. It cannot actively drive the bus HIGH.

The bus reaches logic HIGH through an external pull-up resistor.

### Why Open-Drain?

If two push-pull devices are connected to the same wire:

- One device may drive the line HIGH.
- Another device may drive the line LOW.
- This creates bus contention and potentially excessive current.

Open-drain signaling avoids this type of direct output conflict.

### Open-Drain Operation

| Device Output | Transistor | Bus Condition |
|---|---|---|
| 0 | ON | LOW |
| 1 | OFF | Released |
| Z | OFF | Released |

When all devices release the bus, the pull-up resistor brings the line HIGH.

### Wired-AND Logic

The shared bus behaves like a wired-AND connection.

| Device A | Device B | Bus Output |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

This mechanism enables safe acknowledgment, clock stretching, and multi-master arbitration.

### Verilog Implementation

```verilog
// Open-drain SCL
assign scl = (scl_out == 1'b0) ? 1'b0 : 1'bz;

// Open-drain SDA
assign sda = (sda_out == 1'b0) ? 1'b0 : 1'bz;

// Read actual bus values
assign sda_in = sda;
assign scl_in = scl;
```

**Important:** Logic `1` in the output control releases the bus; it does not actively drive HIGH.

---

## 4. I2C Communication Protocol

An I2C communication transaction generally follows this sequence:

```text
START
  |
  v
7-bit Slave Address + R/W Bit
  |
  v
ACK / NACK
  |
  v
8-bit Data
  |
  v
ACK / NACK
  |
  v
STOP
```

### 4.1 START Condition

A START condition indicates the beginning of communication.

- SDA transitions from HIGH to LOW.
- SCL remains HIGH during the transition.

### 4.2 Slave Address and R/W Bit

I2C commonly uses 7-bit slave addressing.

The first transmitted byte contains:

| Bits | Description |
|---|---|
| [7:1] | 7-bit Slave Address |
| [0] | Read/Write bit |

- `0` – Master writes data to the slave.
- `1` – Master reads data from the slave.

The address and R/W bit together form an 8-bit transmitted byte.

### 4.3 ACK and NACK

After every 8 transmitted bits, the receiver responds during the ninth clock pulse.

- **ACK (0):** Receiver pulls SDA LOW.
- **NACK (1):** Receiver leaves SDA released HIGH.

The transmitter must release SDA during the acknowledgment clock.

### 4.4 Data Transfer

- Data is transmitted MSB first.
- Each data byte contains 8 bits.
- Every byte is followed by an ACK/NACK bit.
- Multiple bytes can be transferred within one transaction.

### 4.5 STOP Condition

A STOP condition indicates the end of communication.

- SDA transitions from LOW to HIGH.
- SCL remains HIGH during the transition.

---

## 5. I2C Timing Requirements

One of the most important concepts in I2C RTL design is data synchronization with the SCL clock.

### Golden Rule

**SDA must remain stable while SCL is HIGH.**

SDA normally changes only when SCL is LOW.

The exceptions are:

- START condition: SDA HIGH-to-LOW while SCL is HIGH.
- STOP condition: SDA LOW-to-HIGH while SCL is HIGH.

Following this rule prevents unintended START and STOP conditions.

### 4-Phase SCL Generation

For this implementation, each I2C clock period is divided into four phases using a clock-enable tick.

| Phase | SCL | Operation |
|---|---|---|
| Phase 0 | LOW | Change or prepare SDA data. |
| Phase 1 | Rising | Release SCL and allow the bus to settle. |
| Phase 2 | HIGH | Sample SDA or ACK/NACK. |
| Phase 3 | Falling | Pull SCL LOW and complete the clock pulse. |

### Why Four Phases?

Four phases provide separate timing windows for:

- SDA data setup.
- SCL rising-edge settling.
- SDA sampling.
- SCL falling-edge timing.

This makes the RTL easier to organize and helps satisfy I2C timing requirements.

---

## 6. SCL Clock Generation Using Clock Enable

Instead of generating a separate internal clock using a clock divider, the design uses the main system clock and a clock-enable pulse.

This keeps the sequential logic in a single clock domain.

### Example Parameters

```verilog
parameter CLK_FREQ = 50_000_000;
parameter I2C_FREQ = 100_000;
```

### Quarter-Period Calculation

Each SCL period is divided into four equal timing intervals.

```verilog
localparam QUARTER_PERIOD =
    CLK_FREQ / (I2C_FREQ * 4);

localparam CNT_WIDTH =
    (QUARTER_PERIOD <= 1) ? 1 : $clog2(QUARTER_PERIOD);
```

For a 50 MHz system clock and 100 kHz I2C clock:

```text
System Clock       = 50 MHz
I2C Clock          = 100 kHz

SCL Period         = 10 us
Quarter Period     = 2.5 us
System Clock Period= 20 ns

Quarter Count      = 2.5 us / 20 ns
                   = 125 clock cycles
```

Therefore, the counter requires 7 bits.

**Important:** `$clog2(125)` returns 7. Do not use `[QUARTER_PERIOD-1:0]` as a counter declaration, because that creates a 125-bit register.

---

## 7. Clock Stretching

Clock stretching is a feature that allows a slave device to temporarily pause communication.

### How It Works

1. Master releases SCL to allow it to go HIGH.
2. Slave holds SCL LOW.
3. Master detects that the actual SCL bus is still LOW.
4. Master waits until the slave releases SCL.
5. SCL becomes HIGH through the pull-up resistor.
6. Communication resumes.

**RTL consideration:** The master must monitor the actual SCL bus level rather than assuming that releasing its output automatically makes SCL HIGH.

---

## 8. Metastability and Synchronization

SDA and SCL are external signals and may be asynchronous to the FPGA system clock.

Sampling asynchronous inputs directly can cause metastability.

A common approach is to use a two-stage synchronizer.

### Two-Stage Synchronizer

```verilog
always @(posedge clk or negedge reset_n) begin
    if (!reset_n) begin
        sda_sync1 <= 1'b1;
        sda_sync2 <= 1'b1;

        scl_sync1 <= 1'b1;
        scl_sync2 <= 1'b1;
    end
    else begin
        sda_sync1 <= sda;
        sda_sync2 <= sda_sync1;

        scl_sync1 <= scl;
        scl_sync2 <= scl_sync1;
    end
end
```

The FSM uses the synchronized signals for bus monitoring.

Note: Synchronization introduces latency, which must be considered in timing control. For FPGA implementation, synchronizer registers should also be protected from optimization and appropriately constrained.

---

## 9. RTL Architecture and FSM Design

The I2C master controller can be implemented using a finite state machine.

### Proposed FSM States

| State | Description |
|---|---|
| IDLE | Wait for a new transaction. |
| START | Generate the START condition. |
| ADDR | Transmit the slave address and R/W bit. |
| ACK_ADDR | Receive the slave address acknowledgment. |
| WRITE_DATA | Transmit an 8-bit data byte. |
| ACK_DATA | Receive acknowledgment after data transmission. |
| READ_DATA | Receive an 8-bit data byte from the slave. |
| SEND_ACK | Send ACK/NACK to the slave after receiving data. |
| STOP | Generate the STOP condition. |

### Important Internal Registers

| Register | Width | Purpose |
|---|---|---|
| `state` | 4 bits | Stores the current FSM state. |
| `tx_shift` | 8 bits | Holds the byte being transmitted. |
| `rx_shift` | 8 bits | Stores the received data. |
| `bit_cnt` | 3 bits | Tracks the 8-bit data transfer. |
| `rw_reg` | 1 bit | Stores the read/write operation. |
| `clk_cnt` | Depends on parameters | Generates quarter-period timing. |
| `phase` | 2 bits | Tracks the four SCL phases. |

The FSM and datapath work together to control the complete I2C transaction.

---

## 10. Project Implementation Steps

The design should be developed incrementally rather than implementing the complete protocol in one step.

### Step 1: Define Module Interface

Define the required input and output ports.

**Inputs:**
- `clk`
- `reset_n`
- `start`
- `addr[6:0]`
- `rw`
- `write_data[7:0]`

**Outputs:**
- `read_data[7:0]`
- `busy`
- `done`
- `ack_error`

**Bidirectional bus:**
- `sda`
- `scl`

Use `inout wire` for SDA and SCL to support open-drain signaling.

### Step 2: Implement Open-Drain Logic

Implement the tri-state output control for SDA and SCL.

Verify that:
- The master can pull SDA LOW.
- The master can release SDA.
- The master can pull SCL LOW.
- The master can release SCL.
- The external pull-up brings released lines HIGH.

### Step 3: Implement the Clock-Enable Generator

Create the quarter-period counter and phase control.

Verify that the generated timing corresponds to the configured I2C frequency.

### Step 4: Implement START and STOP Generation

Implement START and STOP conditions independently.

Verify the correct SDA transitions while SCL is HIGH.

### Step 5: Implement Address Transmission

Load the 7-bit slave address and R/W bit into the transmit shift register.

Transmit the address MSB first.

### Step 6: Implement ACK/NACK Detection

Release SDA during the ninth clock pulse and sample the actual SDA bus value.

- LOW indicates ACK.
- HIGH indicates NACK.

Set the acknowledgment error flag when appropriate.

### Step 7: Implement Data Transmission

Load the 8-bit write data into the transmit shift register.

Transmit one bit at a time, MSB first.

### Step 8: Implement Data Reception

Release SDA so the slave can drive the bus.

Sample the received data during the appropriate SCL HIGH phase and shift it into the receive register.

### Step 9: Implement Master ACK/NACK

After receiving a byte:
- Master sends ACK when it wants another byte.
- Master sends NACK when it wants to finish reading.

### Step 10: Integrate the FSM

Connect the individual operations through the main FSM.

Verify the complete sequence:

```text
IDLE
  |
START
  |
ADDR
  |
ACK_ADDR
  |
WRITE_DATA / READ_DATA
  |
ACK_DATA / SEND_ACK
  |
STOP
  |
IDLE
```

### Step 11: Implement Clock Stretching

Monitor the actual SCL bus level and pause the timing sequence whenever the slave holds SCL LOW.

### Step 12: Verify the Complete Design

Create a testbench and a behavioral I2C slave model.

Verify write and read transactions, acknowledgment handling, and timing behavior.

---

## 11. Common Verilog Coding Considerations

### 11.1 Multiple Statements Inside if/else

Always use `begin` and `end` when an `if` or `else` branch contains multiple statements.

```verilog
if (condition) begin
    statement1;
    statement2;
end
else begin
    statement3;
    statement4;
end
```

Without `begin` and `end`, only the first statement belongs to the conditional branch.

### 11.2 Counter Width

Use `$clog2()` to calculate the required counter width.

```verilog
localparam CNT_WIDTH =
    (QUARTER_PERIOD <= 1) ? 1 : $clog2(QUARTER_PERIOD);

reg [CNT_WIDTH-1:0] clk_cnt;
```

### 11.3 Shift Register Operation

Transmit MSB first.

```verilog
tx_shift <= {tx_shift[6:0], 1'b0};
```

Receive data by shifting the sampled bit into the register.

```verilog
rx_shift <= {rx_shift[6:0], sda_sync2};
```

### 11.4 SCL Direction

The master must be able to pull SCL LOW and release it.

Therefore, SCL must support bidirectional open-drain bus operation, not simply be declared as an input.

### 11.5 ACK/NACK Handling

Always release SDA before sampling an acknowledgment from the slave.

The master and slave must not drive conflicting values during the ninth clock pulse.

---

## 12. Project File Structure

Recommended repository structure:

```text
I2C-Master-Controller/
│
├── rtl/
│   └── i2c_master.v
│
├── simulation/
│   ├── i2c_slave_model.v
│   ├── i2c_tb.v
│   └── pullup_model.v
│
├── docs/
│   ├── i2c_protocol.md
│   └── timing_diagrams/
│
├── waveform/
│
├── README.md
│
└── .gitignore
```

### File Description

| File | Description |
|---|---|
| `i2c_master.v` | Main synthesizable I2C master RTL. |
| `i2c_slave_model.v` | Behavioral slave model for simulation. |
| `i2c_tb.v` | Testbench containing clock, reset, and test scenarios. |
| `pullup_model.v` | Optional simulation pull-up model. |
| `i2c_protocol.md` | Additional protocol documentation. |
| `timing_diagrams/` | I2C timing reference diagrams. |

---

## 13. Verification Plan

The design should be verified using simulation before FPGA implementation.

### Basic Test Scenarios

| Test Case | Expected Result |
|---|---|
| Reset operation | FSM enters IDLE state. |
| Bus idle | SDA and SCL remain HIGH. |
| START condition | SDA falls while SCL is HIGH. |
| Address transmission | Correct 7-bit address and R/W bit transmitted. |
| Slave ACK | Master detects ACK correctly. |
| Slave NACK | Master detects NACK correctly. |
| Data write | Correct 8-bit data transmitted. |
| Data read | Correct 8-bit data received. |
| Master ACK | Slave receives ACK after a read byte. |
| Master NACK | Slave receives NACK after the final read byte. |
| STOP condition | SDA rises while SCL is HIGH. |
| Clock stretching | Master waits while SCL is held LOW. |
| Multiple transactions | Multiple START/STOP sequences work correctly. |

### Waveform Signals to Observe

- `clk`
- `reset_n`
- `state`
- `phase`
- `scl`
- `sda`
- `tx_shift`
- `rx_shift`
- `bit_cnt`
- `ack_error`
- `busy`
- `done`

---

## 14. I2C Speed Modes

| Mode | Maximum Clock Frequency |
|---|---:|
| Standard Mode | 100 kHz |
| Fast Mode | 400 kHz |
| Fast Mode Plus | 1 MHz |
| High-Speed Mode | 3.4 MHz |

The initial implementation will target Standard Mode (100 kHz). Fast Mode (400 kHz) can be considered as a subsequent enhancement.

---

## 15. UART vs I2C vs SPI

| Feature | UART | I2C | SPI |
|---|---|---|---|
| Communication | Asynchronous | Synchronous | Synchronous |
| Signal Lines | TX, RX | SDA, SCL | MOSI, MISO, SCK, CS |
| Addressing | No built-in addressing | Built-in addressing | Chip Select |
| Clock | No shared clock | Shared clock | Shared clock |
| Duplex | Full duplex | Half duplex | Full duplex |
| Hardware Complexity | Low | Medium | Low to Medium |

---

## 16. Future Enhancements

Possible improvements after completing the basic I2C master:

- Support for 10-bit addressing.
- Support for repeated START conditions.
- Multiple-byte read and write operations.
- Fast Mode (400 kHz) support.
- Multi-master arbitration.
- Improved clock stretching support.
- APB interface integration.
- SystemVerilog-based verification environment.
- FPGA implementation and hardware validation.

---

## 17. Learning Resources

- [NXP I2C-bus Specification and User Manual](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [NXP Semiconductors](https://www.nxp.com/)
- [Verilog HDL Documentation](https://www.chipverify.com/verilog/verilog-tutorial)

---

## 18. Conclusion

This project provides a practical understanding of the I2C communication protocol and its RTL implementation using Verilog HDL.

By developing the controller step by step, the project covers important digital design concepts such as:

- Open-drain bus architecture.
- Finite State Machine design.
- Clock-enable generation.
- Shift register operations.
- Serial communication.
- Synchronization and timing control.
- RTL simulation and debugging.

The ultimate goal is to develop a reliable, synthesizable I2C Master Controller that can communicate with multiple I2C slave devices.

**Design Approach:** Fundamentals → Timing Design → RTL Implementation → Simulation → Verification → FPGA Validation.
