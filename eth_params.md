# M20 DWC Ethernet HSE 100GMAC Defines and Parameters - Complete List

This document consolidates **ALL** defines and parameters from the m20 component files:
- `mac_m20_DWC_ether_hse_100gmac_cc_constants.vh`
- `mac_m20_DWC_ether_hse_100gmac_pkg.sv`
- `mac_m20_DWC_ether_hse_statistics_pkg.sv`

---

## Table of Contents
1. [Simulation Options](#simulation-options)
2. [BCM Options](#bcm-options)
3. [DFF Synchronizers (BCM)](#dff-synchronizers-bcm)
4. [Clock and Reset Options](#clock-and-reset-options)
5. [MAC 100G Customer Configurable Options](#mac-100g-customer-configurable-options)
6. [Structural Options](#structural-options)
7. [Register Reset Values](#register-reset-values)
8. [BCM Config Parameters](#bcm-config-parameters)
9. [MAC Statistics Add-on Parameters](#mac-statistics-add-on-parameters)
10. [Package Parameters - General Options](#package-parameters---general-options)
11. [Package Parameters - Registering of Main Interfaces](#package-parameters---registering-of-main-interfaces)
12. [Package Parameters - FIFO/AXI4S Interface Configuration](#package-parameters---fifoaxi4s-interface-configuration)
13. [Package Parameters - Transmit and Receive Buffer Configuration](#package-parameters---transmit-and-receive-buffer-configuration)
14. [Package Parameters - Internal Parameters](#package-parameters---internal-parameters)
15. [Statistics Package Parameters](#statistics-package-parameters)

---

## Simulation Options

### `SNPS_ASSERT_ON`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: Always
- **Description**: Enable SVA assertions in the RTL for simulations

### `DWC_EHPC_MAC100G_SVA_ENABLE`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: Always
- **Description**: Enable MAC specific SVA assertions in the RTL for simulations

### `DWC_EHPC_SVA_ENABLE`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: Always
- **Description**: Enable DWCLIB SVA assertions in the RTL for simulations

### `DWC_BCM_SNPS_ASSERT_ON`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: Always
- **Description**: Enable BCM SVA assertions in the RTL for simulations

### `DWC_EHPC_SVA_CONTROL`
- **Type**: `define (conditional - defined via `ifndef)
- **Value**: `1'b1`
- **Description**: Global control for dynamically controlling SVA assertions in shared code

### `DWC_EHPC_MAC100G_SVA_CONTROL`
- **Type**: `define (conditional - defined via `ifndef)
- **Value**: ``mac_m20_DWC_EHPC_SVA_CONTROL`
- **Description**: Project-specific control for dynamically controlling SVA assertions in shared code

### `DWC_EHPC_MAC100G_SVA_EXPECT_ERRORS`
- **Type**: `define
- **Value**: `1'b1`
- **Description**: In simulations this should be overridden to a testbench controlled signal that can selectively be set to 1 when errors are expected. This disables some assertions in the RTL that fail when errors are present.

---

## BCM Options

### `DWC_ETHER_HSE_BCM_PREFIX`
- **Type**: `define
- **Value**: `mac_m20_DWC_ether_hse`
- **Description**: Prefix for the DWC libraries to use. Once the coreTools scripts are created this needs to be replaced by the project name, dwc_ehpc_mac16, or whatever prefix is selected. Default in RTL should be DWC_ether_hse

### `DWC_ETHER_HSE_BCM_INST_NAME(prefix,bcm)`
- **Type**: `define macro function
- **Value**: `prefix``_``bcm`
- **Description**: Macro to name the BCM instances. Necessary to have it here if the project instantiates BCM libraries directly without using the dwclib components.

---

## DFF Synchronizers (BCM)

### `DWC_EHPC_MAC100G_F_SYNC_TYPE__REG_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: F_SYNC_TYPE for BCM synchronizer for instances going to the target reg_clk domain. Options: 0: no synchronizer, 1: 2-stage negedge-posedge, 2: 2-stage all posedge, 3: 3-stage all posedge, 4: 4-stage all posedge

### `DWC_EHPC_MAC100G_F_SYNC_TYPE__REF_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: F_SYNC_TYPE for BCM synchronizer for instances going to the target ref_clk domain (cgmii_txclk and cgmii_rxclk)

### `DWC_EHPC_MAC100G_F_SYNC_TYPE__FF_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: F_SYNC_TYPE for BCM synchronizer for instances going to the target ff_clk domain (ff_tx_clk and ff_rx_clk)

### `DWC_EHPC_MAC100G_F_SYNC_TYPE__PCS_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: F_SYNC_TYPE for BCM synchronizer for instances going to the target pcs_clk domain

---

## Clock and Reset Options

### `SET_RESET_ASYNC`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Enable this option to enable asynchronous resets to all DFFs. When cleared all reset input pins are synchronous.

### `CLK_RST_F(clk, rst)`
- **Type**: `define macro function
- **Value**: `posedge clk or posedge rst`
- **Description**: Functional macro to use as sensitivity list for the processes that instantiate flip-flops. Asynchronous reset, sensibility on both clk and rst.

### `DWC_EHPC_MAC100G_TXFF_SYNC`
- **Type**: `define
- **Value**: `defined` (default: `0`)
- **Values**: `0`, `1`
- **Description**: When this option is enabled the transmit FIFO interface is synchronous to the MAC transmit datapath. This requires the ff_tx_clk and cgmii_txclk to be synchronous. Setting this options removes the gray coded pointer synchronization in the TX FIFO to reduce the latency.

### `DWC_EHPC_MAC100G_RXFF_SYNC`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When this option is enabled the receive FIFO interface is synchronous to the MAC receive datapath. This requires the ff_rx_clk and cgmii_rxclk to be synchronous. Setting this options removes the gray coded pointer synchronization in the RX FIFO to reduce the latency, if the FIFO is present.

---

## MAC 100G Customer Configurable Options

### `DWC_EHPC_MAC100G_RXFIFO`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC100G_RXFF_SYNC == 1`, else `1`)
- **Values**: `0`, `1`
- **Enabled**: When `DWC_EHPC_MAC100G_RXFF_SYNC==1`
- **Description**: When this option is enabled a FIFO is instantiated between the MAC and the receive application interface. This FIFO is used for CDC when the interface is asynchronous, and is normally not required when the receive application interface is synchronous.

### `DWC_EHPC_MAC100G_MEM_DELAY2`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Enabling this option configures the MAC to be compatible with SRAMs having 2 cycles of read latency. When the option is disabled the SRAMs must have 1 cycle of read latency. This parameter applies only to the transmit and receive FIFOs in the application interface, and not to the statistics counters SRAMS or the PCS CDC FIFOs.

### `DWC_EHPC_MAC100G_AXI4S`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: When enabled the application interface is changed to be compatible with AXI4-Streaming. An adapter is instantiated in the MAC to convert the native FIFO interface to AXI4-S.

### `DWC_EHPC_MAC100G_USER_PREAMBLE_ENA`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Enable this option to support custom preambles on transmission (ff_tx_preamble) and to present the receive's frame preamble for received frames (ff_rx_preamble).

### `DWC_EHPC_MAC100G_SHORT_PREAM`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: When `DWC_EHPC_MAC100G_USER_PREAMBLE_ENA` is defined
- **Description**: Enable support for short preamble modes (1 and 4 bytes). Requires DWC_EHPC_MAC100G_USER_PREAMBLE_ENA to be defined as well. The length is configurable via host controllable registers. Only one length can be active.

### `DWC_EHPC_MAC100G_SHORT_CRC`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: Enable support for 0-byte, 1-byte and 2-bytes FCS lengths on top of the standard 4 bytes. The length is configurable via registers and only one length can be active.

### `DWC_EHPC_MAC100G_TX_CRC_OVR`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When enabled the application can request the MAC to override the FCS of a frame via the input pin ff_tx_crc_ovr additionally to the MAC appending an FCS, or not changing the FCS.

### `DWC_EHPC_MAC100G_TX_CRC_INV`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When enabled the application can request the MAC to invert (or mask) the FCS by applying the mask programmed in the register CRC_INV_MASK.

### `DWC_EHPC_MAC100G_1SIF`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: When enables the MAC supports updates to the correction field and 64-bit timestamp of PTP frames.

### `DWC_EHPC_MAC100G_RX_TS_NS_WIDTH`
- **Type**: `define
- **Value**: `64`
- **Values**: `32`, ..., `72`
- **Description**: This parameter sets the Width for the receive timer interface (frc_rx_in) and the returned timestamp signal (ff_rx_ts). This width includes seconds and nanoseconds.

### `DWC_EHPC_MAC100G_TX_TS_NS_WIDTH`
- **Type**: `define
- **Value**: `64`
- **Values**: `32`, ..., `72`
- **Description**: This parameter sets the width for the transmit timer interface (frc_tx_in) and the returned timestamp signal (tx_ts). This width includes seconds and nanoseconds.

### `DWC_EHPC_MAC100G_TS_FRAC_NS_ENABLE`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: When enabled the MAC supports the fractional nanosecond field in Timestamp and the Timestamp related ports.

### `DWC_EHPC_MAC100G_TS_FRAC_NS_BITS`
- **Type**: `define
- **Value**: `0`
- **Values**: When `DWC_EHPC_MAC100G_TS_FRAC_NS_ENABLE==1`: `((DWC_EHPC_MAC100G_1SIF==1)? 8 : 1)` to `8`, else `0`
- **Enabled**: When `DWC_EHPC_MAC100G_TS_FRAC_NS_ENABLE==1`
- **Description**: Width for the Fractional nanosecond field in Timestamp and the Timestamp related ports.

### `DWC_EHPC_MAC100G_PFC_16PRI`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: When enabled the MAC can transmit and receive PFC frames with up to 16 priorities (traffic classes). Extends the width of the xoff_gen and pause_on signals to 16 bits and adds 8 more registers for the quanta and threshold controls.

### `DWC_EHPC_MAC100G_SPECIFIC_CF_GEN`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: Enables specific control frames generation via the interface cf_*. This enables transmission of sideband MAC control frames with minimal payloads.

### `DWC_EHPC_MAC100G_RX_FILTER_SUPPORT`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: Enables basic RX frame filtering based on the MAC destination frame address.

### `DWC_EHPC_MAC100G_MAGIC_PKT_SUPPORT`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: Enables support for Magic packet detection.

### `DWC_EHPC_MAC100G_PFC_LINK_PAUSE`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: PFC-LinkPause Emulation. Enables transmission and detection of PFC-LP frames (all enables = 1, all quantas non-zero) as a special frame when the MAC is configured for PFC mode.

### `DWC_EHPC_MAC100G_USX_PCH`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: When enabled the MAC encodes and decodes PCH headers in the frame preamble for supporting US(X)GMII(-M).

### `DWC_EHPC_MAC100G_INV_LOOPBACK`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When enabled the MAC instantiates a loopback between ff_rx->ff_tx. This requires both ff_rx_clk and ff_tx_clk to be in the same clock domain.

### `DWC_EHPC_MAC100G_VL_IP_UDP_LAYER`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: When enabled the MAC exports a few signals needed to connect to the VLAN and UDP filtering layer.

### `DWC_EHPC_MAC100G_PARITY_PROT`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: When enabled the MAC protects the data and control signals up to / from the CRC generation / checking. NOTE: This feature is not supported anymore and has been deprecated.

### `DWC_EHPC_MAC100G_TXFF_RDEN_REG`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When enabled a register is added to the pin txd_rden to reduce the combinatorial logic in this pin. When enabled one extra entry in the TX decoupling FIFO is added.

---

## Structural Options

### `DWC_EHPC_MAC100G_ASYNC_MII`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Asynchronous PCS interface. Enables asynchronous MII interface: this adds support for 200G via a 256-bit CDMII interface, and 1G to 100G via a multiplexed 128-bit CGMII interface. The interface is asynchronous: mii_clk drives the PCS-side signals, whereas ref_clk connects to the MAC logic (cgmii_txclk and cgmii_rxclk). TSU signals are also present and an internal adapter is instantiated.

### `DWC_EHPC_MAC100G_DIFFERENT_TX_RX_REF_CLK`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC100G_ASYNC_MII==0`, then `1`)
- **Values**: `0`, `1`
- **Description**: Enable this option if the clocks cgmii_rxclk and cgmii_txclk have different sources. Must remain disabled if the option DWC_EHPC_MAC100G_ASYNC_MII is enabled. Enabling this options adds synchronizers between signals from cgmii_rxclk to cgmii_txclk, and from reg_clk to cgmii_rxclk.

### `DWC_EHPC_MAC100G_MAC_ISTATS`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: When this feature is enabled the MAC instantiates a counter bank for the receive and transmit per-frame statistics. This requires three additional SRAMs and one more host interface.

### `DWC_EHPC_MAC100G_MAC_STATS_EXT`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When this feature is enabled the MAC instantiates the rsv_stat and tsv_stat pins to provide per-frame statistics at the top-level. This option can be enabled together when the internal statistics counters, but must be enabled if the internal statistics counters are not instantiated.

---

## Register Reset Values

### `DWC_EHPC_MAC100G_R_CORE_ID_RST`
- **Type**: `define
- **Value**: `32'h47353333`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Core-ID for this MAC core

### `DWC_EHPC_MAC100G_R_VER_NUMBER_RST`
- **Type**: `define
- **Value**: `32'h30323034`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Version Number of the generated package

### `DWC_EHPC_MAC100G_R_VER_TYPE_RST`
- **Type**: `define
- **Value**: `32'h65613030`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Version Type of the generated package

### `DWC_EHPC_MAC100G_R_CORE_TS_HHMM_RST`
- **Type**: `define
- **Value**: `32'h31373537`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Timestamp when the RTL was generated in HHMM

### `DWC_EHPC_MAC100G_R_CORE_TS_MMDD_RST`
- **Type**: `define
- **Value**: `32'h31323136`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Date when the RTL was generated in MMDD

### `DWC_EHPC_MAC100G_R_CORE_TS_YYYY_RST`
- **Type**: `define
- **Value**: `32'h32303235`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Year when the RTL was generated in YYYY

---

## BCM Config Parameters

### `RM_BCM00_MX`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm00_mx.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM00_AND`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm00_and.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM00_NAND`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm00_nand.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM03`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm03.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM21`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm21.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM23`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm23.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM22`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm22.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM25`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm25.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM26`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm26.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM05`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm05.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM06`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm06.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM07`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm07.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM57`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm57.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM58`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm58.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_BCM02_CDC`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm02_cdc.sv will be enable/present in the design.
- **Value**: `(default)` = `0`

### `RM_SVA01`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva01.sv will be enable/present in the design.

### `RM_SVA02`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva02.sv will be enable/present in the design.

### `RM_SVA03`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva03.sv will be enable/present in the design.

### `RM_SVA04`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva04.sv will be enable/present in the design.

### `RM_SVA05`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva05.sv will be enable/present in the design.

### `RM_SVA06`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva06.sv will be enable/present in the design.

### `RM_SVA07`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva07.sv will be enable/present in the design.

### `RM_SVA08`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva08.sv will be enable/present in the design.

### `RM_SVA12_B`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva12_b.sv will be enable/present in the design.

### `RM_SVA12_C`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva12_c.sv will be enable/present in the design.

### `RM_BVM02`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bvm02.sv will be enable/present in the design.

---

## MAC Statistics Add-on Parameters

### `DWC_EHPC_MAC_STATS_SVA_CONTROL`
- **Type**: `define (conditional)
- **Value**: ``mac_m20_DWC_EHPC_SVA_CONTROL`
- **Description**: Project-specific control for dynamically controlling SVA assertions in shared code

### `DWC_EHPC_MAC_STATS_SVA_ENABLE`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: Always
- **Description**: Enable MAC specific SVA assertions in the RTL for simulations

### `DWC_EHPC_MAC_STATS_F_SYNC_TYPE__REF_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: Synchronizer stages in Statistics Addon for signals going into the ref_clk domain

### `DWC_EHPC_MAC_STATS_F_SYNC_TYPE__REG_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: Synchronizer stages in Statistics Addon for signals going into the reg domain

### `DWC_EHPC_MAC_STATS_PORTS`
- **Type**: `define
- **Value**: `1`
- **Values**: `1`, `2`, `3`, `4`, `8`
- **Description**: Number of MAC statistics channels.

### `DWC_EHPC_MAC_STATS_PORT0`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 0 is present

### `DWC_EHPC_MAC_STATS_PORT1`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS >= 2`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 1 is present

### `DWC_EHPC_MAC_STATS_PORT2`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS >= 3`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 2 is present

### `DWC_EHPC_MAC_STATS_PORT3`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS >= 4`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 3 is present

### `DWC_EHPC_MAC_STATS_PORT4`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS >= 8`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 4 is present

### `DWC_EHPC_MAC_STATS_PORT5`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS >= 8`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 5 is present

### `DWC_EHPC_MAC_STATS_PORT6`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS >= 8`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 6 is present

### `DWC_EHPC_MAC_STATS_PORT7`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS >= 8`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 7 is present

### `DWC_EHPC_MAC_STATS_PFC_16PRI`
- **Type**: `define
- **Value**: `0`
- **Values**: Integer range
- **Description**: Select to support 16 PFC CBFC statistic counters. When disabled only 8 CBFC statistic counters are supported.

### `DWC_EHPC_MAC_STATS_CNT_SATURATE`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When enabled the MAC Statistics counters support a saturation option. This requires additional logic. The saturation option can be enabled and disabled via a configuration register

---

## Package Parameters - General Options

### `PFC_PRIORITIES`
- **Type**: parameter
- **Value**: `8` (when `DWC_EHPC_MAC100G_PFC_16PRI==1`, then `16`)
- **Values**: Integer range
- **Description**: Number of PFC priorities supported. This is defined by the option DWC_EHPC_MAC100G_PFC_16PRI and it is not configurable independently.

### `TS_FRAC_NS_BITS`
- **Type**: parameter
- **Value**: `(default)` = `0` (from `DWC_EHPC_MAC100G_TS_FRAC_NS_BITS`)
- **Values**: Integer range
- **Description**: Width for the Fractional nanosecond field in Timestamp and the Timestamp related ports.

### `TS_DELTA_WIDTH`
- **Type**: parameter
- **Value**: `48` (when `DWC_EHPC_MAC100G_TS_FRAC_NS_ENABLE==1`, then `56`)
- **Values**: `48`, `56`
- **Enabled**: When `DWC_EHPC_MAC100G_1SIF==1`
- **Description**: Width of frc_in_delta port.

### `TS_CF_WIDTH`
- **Type**: parameter
- **Value**: `48` (when `DWC_EHPC_MAC100G_TS_FRAC_NS_ENABLE==1`, then `56`)
- **Values**: `48`, `56`
- **Enabled**: When `DWC_EHPC_MAC100G_1SIF==1`
- **Description**: Width of correction field.

### `TX_TS_WIDTH`
- **Type**: parameter
- **Value**: `64` (function of `DWC_EHPC_MAC100G_TX_TS_NS_WIDTH + DWC_EHPC_MAC100G_TS_FRAC_NS_BITS`)
- **Values**: Integer range
- **Description**: This parameter sets the width for the transmit timer interface (frc_tx_in) and the returned timestamp signal (tx_ts). This width includes seconds and nanoseconds and fractional nanoseconds if applicable.

### `TS_WIDTH`
- **Type**: parameter
- **Value**: `64` (function of `DWC_EHPC_MAC100G_RX_TS_NS_WIDTH + DWC_EHPC_MAC100G_TS_FRAC_NS_BITS`)
- **Values**: Integer range
- **Description**: This parameter sets the Width for the receive timer interface (frc_rx_in) and the returned timestamp signal (ff_rx_ts). This width includes seconds and nanoseconds and fractional nanoseconds if applicable.

### `TSID_WIDTH`
- **Type**: parameter
- **Value**: `4`
- **Values**: `4`, ..., `16`
- **Description**: Width of the ID field in the input signal ff_tx_tsid used to correlate the returned timestamps with the transmitted frame.

### `FF_TX_ID_WIDTH`
- **Type**: parameter
- **Value**: `4` (when `DWC_EHPC_MAC100G_1SIF==1`, then `13+TSID_WIDTH`, else `TSID_WIDTH`)
- **Values**: Integer range
- **Description**: Width of the input pin ff_tx_id

### `TX_RX_TS_WIDTH`
- **Type**: parameter
- **Value**: `32` (`32+(DWC_EHPC_MAC100G_TS_FRAC_NS_BITS)`)
- **Values**: `30`, `32`, `38`, `40`
- **Enabled**: When `DWC_EHPC_MAC100G_1SIF==1`
- **Description**: Width for the receive timestamp passed over to the transmit interface via the input pin ff_tx_rx_ts_ns. This parameter is only relevant for 1-step operations and it is used to calculate the residency time for PTP frames.

### `USXM_SUBPORT`
- **Type**: parameter
- **Value**: `4'h0`
- **Values**: `0x0`, ..., `0xf`
- **Enabled**: When `DWC_EHPC_MAC100G_USX_PCH==1`
- **Description**: This is the default sub-port value to use when generating and checking for USXGMII-M PCH headers. This value can be changed via the control register USX_PCH_CONTROL and this parameter defines the initialization value for the SUBPORT field.

### `SUPPORT_CGMII_RXT0_NEXT`
- **Type**: parameter
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC100G_ASYNC_MII==1`, then `0`, else `1`)
- **Values**: `0` (No), `1` (Yes)
- **Enabled**: When `DWC_EHPC_MAC100G_ASYNC_MII==0`
- **Description**: This parameter should be enabled if the PCS CGMII interface has the signal cgmii_rxt0_next. When this signal is not present this parameter must be set to 0 and the MAC ignores the input pin cgmii_rxt0_next. Enabling this options adds 1 cycle of delay to the input CGMII interface. This parameter must be set to 0 if the option DWC_EHPC_MAC100G_ASYNC_MII is enabled.

### `PAUSE_ENABLE_RESET_VALUE`
- **Type**: parameter
- **Value**: `1'h1` (Enabled)
- **Values**: `0x0` (Disabled), `0x1` (Enabled)
- **Description**: Selects whether the PAUSE function is enabled or disabled when reset is deasserted. This sets the default value for the RX_PAUSE_DIS and TX_PAUSE_DIS fields in the COMMAND_CONFIG register.

### `XGMII_ENABLE_RESET_VALUE`
- **Type**: parameter
- **Value**: `1'h0` (Disabled)
- **Values**: `0x0` (Disabled), `0x1` (Enabled)
- **Description**: Selects the reset value for the control bit XIF_MODE.XGMII_MODE.

### `CRC_INV_MASK_DEFAULT`
- **Type**: parameter
- **Value**: `32'hffffffff`
- **Values**: `0x0`, ..., `0xffffffff`
- **Enabled**: When `DWC_EHPC_MAC100G_TX_CRC_INV==1`
- **Description**: Reset value for the CRC inversion mask register CRC_INV_MASK.

### `CORE_VERSION`
- **Type**: parameter
- **Value**: `8'h2`
- **Values**: `0x0`, ..., `0xff`
- **Description**: Sets the CORE_VERSION field in the REVISION register. Indicates the major version for this release. For example, if version is 2.03, this field value is 0x02.

### `CORE_REVISION`
- **Type**: parameter
- **Value**: `8'h4`
- **Values**: `0x0`, ..., `0xff`
- **Description**: Sets the CORE_REVISION field in the REVISION register. Indicates the minor version of this release. For example, if version is 2.03, this field value is 0x03.

### `CUST_VERSION`
- **Type**: parameter
- **Value**: `16'h2a00`
- **Values**: `0x0`, ..., `0xffff`
- **Description**: Sets the CUSTOMER_REVISION field in the REVISION register. Indicates the release type. For example, if the full version is 2.03a-lca00, this register encodes "lca00" as 0x1a00. For a version like 2.03a-ea01, the field encodes "ea01" as 0x2a01.

### `MDIO_CLK_DIV`
- **Type**: parameter
- **Value**: `9'h28`
- **Values**: `0x0`, ..., `0x1ff`
- **Description**: Default value for the MDIO clock divider in the control register MDIO_CFG_STATUS.

---

## Package Parameters - Registering of Main Interfaces

### `FF_IN_REGISTER`
- **Type**: parameter
- **Value**: `1` (Yes) (when `DWC_EHPC_MAC100G_AXI4S==1 && DWC_EHPC_MAC100G_INV_LOOPBACK==0`, then `0`)
- **Values**: `0` (No), `1` (Yes)
- **Description**: When this option is enabled the MAC instantiates registers to the ff_tx input interface.

### `FF_OUT_REGISTER`
- **Type**: parameter
- **Value**: `1` (Yes) (when `DWC_EHPC_MAC100G_AXI4S==1 && (DWC_EHPC_MAC100G_INV_LOOPBACK==0 || DWC_EHPC_MAC100G_RXFIFO==0)`, then `0`)
- **Values**: `0` (No), `1` (Yes)
- **Description**: When this option is enabled the MAC instantiates registers to the ff_rx output interface.

### `CGMII_RX_REGISTER`
- **Type**: parameter
- **Value**: `(default)` = `0` (No) (when `DWC_EHPC_MAC100G_ASYNC_MII==1`, then `0`, else `1`)
- **Values**: `0` (No), `1` (Yes)
- **Enabled**: When `DWC_EHPC_MAC100G_ASYNC_MII==0`
- **Description**: When this option is enabled the MAC instantiates registers to the cgmii_rx interface. Must be set to 0 if the CDMII interface is present.

### `CGMII_TX_REGISTER`
- **Type**: parameter
- **Value**: `(default)` = `0` (No) (when `DWC_EHPC_MAC100G_ASYNC_MII==1`, then `0`, else `1`)
- **Values**: `0` (No), `1` (Yes)
- **Enabled**: When `DWC_EHPC_MAC100G_ASYNC_MII==0`
- **Description**: When this option is enabled the MAC instantiates registers to the cgmii_tx interface. Must be set to 0 if the CDMII interface is present.

### `XLGMII_RX_REGISTER`
- **Type**: parameter
- **Value**: `(default)` = `0` (No) (when `DWC_EHPC_MAC100G_ASYNC_MII==1`, then `0`, else `1`)
- **Values**: `0` (No), `1` (Yes)
- **Enabled**: When `DWC_EHPC_MAC100G_ASYNC_MII==0`
- **Description**: When this option is enabled the MAC instantiates registers to the xlgmii_rx interface. Must be set to 0 if the CDMII interface is present.

### `XLGMII_TX_REGISTER`
- **Type**: parameter
- **Value**: `(default)` = `0` (No) (when `DWC_EHPC_MAC100G_ASYNC_MII==1`, then `0`, else `1`)
- **Values**: `0` (No), `1` (Yes)
- **Enabled**: When `DWC_EHPC_MAC100G_ASYNC_MII==0`
- **Description**: When this option is enabled the MAC instantiates registers to the xlgmii_tx interface. Must be set to 0 if the CDMII interface is present.

### `FRC_IN_REGISTER`
- **Type**: parameter
- **Value**: `(default)` = `0` (No)
- **Values**: `0` (No), `1` (Yes)
- **Description**: When this option is set the RTL instantiates input registers for the input pins frc_in_tx and frc_in_rx. Must be disabled when using the TSU or some other dynamic timestamp adjustment based on tx_sfd_o and rx_sfd_o.

### `FRC_DELTA_REGISTER`
- **Type**: parameter
- **Value**: `1` (Yes)
- **Values**: `0` (No), `1` (Yes)
- **Description**: When this option is set the RTL instantiates input registers for the input pin frc_delta and peer_delay. Must be disabled when using the TSU or some other dynamic timestamp adjustment based on tx_sfd_o on frc_delta as well.

### `HOST_IF_REGISTER`
- **Type**: parameter
- **Value**: `1` (Yes)
- **Values**: `0` (No), `1` (Yes)
- **Description**: When this option is set the RTL instantiates registers for the reg_* IOs.

---

## Package Parameters - FIFO/AXI4S Interface Configuration

### `EG_WIDTH`
- **Type**: parameter
- **Value**: `512` (documented default: `256`)
- **Values**: `64`, `128`, `256`, `512`
- **Description**: Transmit data application interface width. Defines the width of the transmit application interface, whenever FIFO or AXI4S is selected. 100Gbit/s is supported only with 128,256 and 512. 200Gbit/s operation is supported only with 256/512 bits

### `EG_MOD`
- **Type**: parameter
- **Value**: `6` (function of `EG_WIDTH / 8`)
- **Values**: Integer range
- **Description**: Transmit data application modulo width. Defines the width of the ff_tx_emod signal based on the interface width

### `EG_PAR_WIDTH`
- **Type**: parameter
- **Value**: `8` (function of `EG_WIDTH / 64`)
- **Values**: Integer range
- **Description**: Width of the parity bits. There is 1 parity bit per 64 bits of data

### `ING_WIDTH`
- **Type**: parameter
- **Value**: `512` (same as `EG_WIDTH`, documented default: `256`)
- **Values**: `64`, `128`, `256`, `512`
- **Enabled**: When `DWC_EHPC_MAC100G_INV_LOOPBACK==0`
- **Description**: Receive data application interface width. Defines the width of the transmit application interface, whenever FIFO or AXI4S is selected. 100Gbit/s is supported only with 128 and 256. 200Gbit/s operation is supported only with 256 bits. Should be the same width as the transmit application interface.

### `ING_MOD`
- **Type**: parameter
- **Value**: `6` (function of `ING_WIDTH / 8`)
- **Values**: Integer range
- **Description**: Receive data application modulo width. Defines the width of the ff_rx_mod signal based on the interface width

### `ING_PAR_WIDTH`
- **Type**: parameter
- **Value**: `8` (function of `ING_WIDTH / 64`)
- **Values**: Integer range
- **Description**: Width of the parity bits. There is 1 parity bit per 64 bits of data

### `RX_FF_STAT_WIDTH`
- **Type**: parameter
- **Value**: `25`
- **Values**: Integer range
- **Description**: Width of the internal RX frame status signal

### `TX_FF_STAT_WIDTH`
- **Type**: parameter
- **Value**: `6` (function of `(TX_RX_TS_WIDTH+13)*DWC_EHPC_MAC100G_1SIF + TSID_WIDTH + 1 + 1`)
- **Values**: Integer range
- **Description**: Width of the internal TX frame status signal

---

## Package Parameters - Transmit and Receive Buffer Configuration

### `EG_FIFO`
- **Type**: parameter
- **Value**: `16` (when `DWC_EHPC_MAC100G_TXFF_SYNC==1`, then `16`, else `32`)
- **Values**: `8`, ..., `512`
- **Description**: Transmit data FIFO buffer depth. Defines the depth of the MAC transmit buffer. The depth must be an even number.

### `EG_FFD_WIDTH`
- **Type**: parameter
- **Value**: `529` (function of various defines)
- **Values**: Integer range
- **Description**: Transmit data FIFO data bus width. Defines the width of the data bus based on the MAC configuration

### `EG_ADDR`
- **Type**: parameter
- **Value**: `4` (function of `EG_FIFO`)
- **Values**: Integer range
- **Description**: Transmit data FIFO memory address width.

### `EG_ST_FIFO`
- **Type**: parameter
- **Value**: `16` (same as `EG_FIFO`)
- **Values**: `8`, ..., `512`
- **Description**: Transmit status FIFO buffer depth. Defines the depth of the MAC transmit status buffer. Must have the same depth as the transmit data FIFO in most cases. It is not recommended to use a smaller depth.

### `EG_ST_WIDTH`
- **Type**: parameter
- **Value**: `56` (when `(0)==1`, then `57`, else `56`)
- **Values**: Integer range
- **Description**: Transmit status FIFO buffer data bus width. Defines the width of the MAC transmit status data signals.

### `EG_ST_ADDR`
- **Type**: parameter
- **Value**: `4` (function of `EG_FIFO`)
- **Values**: Integer range
- **Description**: Transmit status FIFO memory address width.

### `EG_USER_WIDTH`
- **Type**: parameter
- **Value**: `65` (function of various defines)
- **Values**: Integer range
- **Description**: This is the width of the signal axi_ttuser. Only relevant when the application interface is AXI4S.

### `ING_FIFO`
- **Type**: parameter
- **Value**: `16` (when `DWC_EHPC_MAC100G_TXFF_SYNC==1`, then `16`, else `32`)
- **Values**: `4`, ..., `512`
- **Enabled**: When `DWC_EHPC_MAC100G_RXFIFO==1`
- **Description**: Ingress data FIFO buffer depth. Defines the depth of the MAC ingress buffer. The depth must be an even number.

### `ING_FFD_WIDTH`
- **Type**: parameter
- **Value**: `634` (function of various defines)
- **Values**: Integer range
- **Description**: Receive data FIFO data bus width. Defines the width of the data bus based on the MAC configuration

### `ING_ADDR`
- **Type**: parameter
- **Value**: `4` (function of `ING_FIFO`)
- **Values**: Integer range
- **Description**: Receive data FIFO memory address width.

### `ING_ST_FIFO`
- **Type**: parameter
- **Value**: `16` (same as `ING_FIFO`)
- **Values**: `8`, ..., `512`
- **Description**: Receive status FIFO buffer depth. Must be the same as the receive FIFO.

### `ING_ST_ADDR`
- **Type**: parameter
- **Value**: `4` (function of `ING_FIFO`)
- **Values**: Integer range
- **Description**: Receive status FIFO memory address width.

### `ING_USER_WIDTH`
- **Type**: parameter
- **Value**: `146` (function of various defines)
- **Values**: Integer range
- **Description**: This is the width of the signal axi_rtuser. Only relevant when the application interface is AXI4S.

### `TS_TX_RETURN_CCF_DEPTH`
- **Type**: parameter
- **Value**: `4`
- **Values**: `4`, ..., `16`
- **Enabled**: When `DWC_EHPC_MAC100G_TXFF_SYNC==0`
- **Description**: Depth for the transmit timestamp clock-crossing FIFO. When using an asynchronous FIFO interface the timestamp return interface instantiates a small CCF into the ff_tx_clk. This parameter controls the depth of this FIFO. Normally a depth of 4 is sufficient, but it may need to be increased to accommodate slower ff_tx_clk frequencies. Any value can be programmed.

### `QTICK_CCF_DEPTH`
- **Type**: parameter
- **Value**: `4`
- **Values**: `4`, ..., `16`
- **Enabled**: When `DWC_EHPC_MAC100G_TXFF_SYNC==0`
- **Description**: Depth for the qtick clock crossing FIFO for the signals tx_qtick and rx_qtick.

---

## Package Parameters - Internal Parameters

### `TS_WIDTH_PCH`
- **Type**: parameter
- **Value**: `64` (function of `TS_WIDTH + (5 * DWC_EHPC_MAC100G_USX_PCH)`)
- **Values**: Integer range
- **Description**: Width of the timestamp with PCH status signals

### `ING_SOP_WIDTH`
- **Type**: parameter
- **Value**: `120` (function of `TS_WIDTH + (56 * DWC_EHPC_MAC100G_USER_PREAMBLE_ENA) + (5 * DWC_EHPC_MAC100G_USX_PCH)`)
- **Values**: Integer range
- **Description**: Width of the internal receive SOP preamble, PCH and timestamp width

### `STAT_FF_WIDTH`
- **Type**: parameter
- **Value**: `49` (function of `41 + PFC_PRIORITIES`)
- **Values**: Integer range
- **Description**: Width of the clock crossing FIFO used when using internal statistics for the receive statistics vector

### `STAT_FF_DEPTH`
- **Type**: parameter
- **Value**: `8`
- **Values**: `4`, ..., `16`
- **Enabled**: When `DWC_EHPC_MAC100G_MAC_ISTATS==1 && DWC_EHPC_MAC100G_DIFFERENT_TX_RX_REF_CLK==0`
- **Description**: Depth of the clock crossing FIFO used when using internal statistics for the receive statistics vector. This FIFO exists when the cgmii_rxclk and cgmii_txclk are from different sources.

### `STAT_FF_LEVEL_WIDTH`
- **Type**: parameter
- **Value**: `4` (function of `STAT_FF_DEPTH + 1`)
- **Values**: Integer range
- **Description**: Bits for the level indication of the CDC FIFO for the receive statistics vector

### `STAT_CNT_WIDTH`
- **Type**: parameter
- **Value**: `64`
- **Values**: Integer range
- **Description**: Width of the Internal statistics counter width. Defines the width of the receive, transmit and capture memory data buses

### `CW_BITS`
- **Type**: parameter
- **Value**: `12`
- **Values**: Integer range
- **Description**: This parameter defines the number of bits to use for the codeword distance block counter inside the TX MII adapter

### `MK_BITS`
- **Type**: parameter
- **Value**: `16`
- **Values**: Integer range
- **Description**: This parameter defines the number of bits to use for the marker distance codeword counter inside the TX MII adapter

### `MIN_CW_PERIOD`
- **Type**: parameter
- **Value**: `20`
- **Values**: Integer range
- **Description**: If the period between cw_start indications from the PCS is less than MIN_CW_PERIOD, the period of the signal mii_tx_tsu[0] is increased by multiplying cw_period_lcl by 2^N such that (cw_period_lcl*2^N) >= MIN_CW_PERIOD

### `CDMII_RX_CCF_WIDTH`
- **Type**: parameter
- **Value**: `292` (function of `4+256+32`)
- **Values**: Integer range
- **Description**: Width for the RX MII adapter CDC FIFO data bus. The bus contains 4 64-bit blocks.

### `CDMII_RX_CCF_DEPTH`
- **Type**: parameter
- **Value**: `10`
- **Values**: `4`, ..., `32`
- **Enabled**: When `DWC_EHPC_MAC100G_ASYNC_MII==1`
- **Description**: Depth for the RX MII adapter CDC FIFO. Does not need to be a power of 2. If the depth is not a power of 2 and even, the RAM depth must be DEPTH+2; if odd, then RAM depth must be DEPTH+1. For example, if setting the depth to 10, the RAM depth must be 12.

### `CDMII_RX_CCF_ADDR`
- **Type**: parameter
- **Value**: `4` (function of `CDMII_RX_CCF_DEPTH`)
- **Values**: Integer range
- **Description**: Width of the RX MII adapter CDC FIFO address bus.

### `CDMII_TX_CCF_WIDTH`
- **Type**: parameter
- **Value**: `301` (function of `256+32+(12)+1`)
- **Values**: Integer range
- **Description**: Width for the TX MII adapter CDC FIFO data bus. The bus contains 4 64-bit blocks plus the word index information.

### `CDMII_TX_CCF_DEPTH`
- **Type**: parameter
- **Value**: `10`
- **Values**: `4`, ..., `32`
- **Enabled**: When `DWC_EHPC_MAC100G_ASYNC_MII==1`
- **Description**: Depth for the TX MII adapter CDC FIFO. Does not need to be a power of 2. If the depth is not a power of 2 and even, the RAM depth must be DEPTH+2; if odd, then RAM depth must be DEPTH+1. For example, if setting the depth to 10, the RAM depth must be 12.

### `CDMII_TX_CCF_ADDR`
- **Type**: parameter
- **Value**: `4` (function of `CDMII_TX_CCF_DEPTH`)
- **Values**: Integer range
- **Description**: Width of the TX MII adapter CDC FIFO address bus.

### `CDMII_TX_CCF_DEPTH_BITS`
- **Type**: parameter
- **Value**: `4` (function of `CDMII_TX_CCF_DEPTH + 1`)
- **Values**: Integer range
- **Description**: Bits to represent the full DEPTH of the FIFO

### `DESK_RLEVEL_WIDTH`
- **Type**: parameter
- **Value**: `9` (documented default: `8`)
- **Values**: `6`, ..., `16`
- **Enabled**: When `DWC_EHPC_MAC100G_ASYNC_MII==1`
- **Description**: Define the number of bits used by the desk_rlevel signals from the PCS and to the TSU.

### `DESK_RLEVEL_AVG_PERIOD`
- **Type**: parameter
- **Value**: `64`
- **Values**: `16`, ..., `512`
- **Enabled**: When `DWC_EHPC_MAC100G_ASYNC_MII==1`
- **Description**: Define the number of cycles to average the desk_rlevel signal for the CDMII and CXLGMII interfaces. The value must be a power of 2

### `MII_TX_MK_CYC_DLY_WIDTH`
- **Type**: parameter
- **Value**: `6`
- **Values**: `4`, ..., `16`
- **Enabled**: When `DWC_EHPC_MAC100G_ASYNC_MII==1`
- **Description**: Define the number of bits used by the input pin c_mii_tx_mk_cyc_dly. The width must match the TSU's width.

### `SD_BIT_SLIP_WIDTH`
- **Type**: parameter
- **Value**: `8`
- **Values**: `4`, ..., `16`
- **Enabled**: When `DWC_EHPC_MAC100G_ASYNC_MII==1`
- **Description**: Define the number of bits used by the signals named sd_bit_slip. The width must match the PCS and TSU widths.

---

## Statistics Package Parameters

### `DWC_EHPC_MAC_STATS_PWIDTH`
- **Type**: parameter
- **Value**: `6`
- **Values**: Integer range
- **Description**: Width of the pre-scaler counters. For MAC rates < 25G can be 3, 25G..50G 4, >50G 6.

### `DWC_EHPC_MAC_STATS_OWIDTH`
- **Type**: parameter
- **Value**: `20`
- **Values**: Integer range
- **Description**: Width of the pre-scaler octet counters.

### `DWC_EHPC_MAC_STATS_PORTS_WD`
- **Type**: parameter
- **Value**: `1` (when `DWC_EHPC_MAC_STATS_PORTS<=2`, then `1`; when `<=4`, then `2`; else `3`)
- **Values**: Integer range
- **Description**: Width to address the number of ports

### `DWC_EHPC_MAC_STATS_REG_ADDR_WIDTH`
- **Type**: parameter
- **Value**: `8` (when `DWC_EHPC_MAC_STATS_PORTS==8`, then `10`; when `==4`, then `9`; else `8`)
- **Values**: Integer range
- **Description**: Width of the reg_sel input pin

### `DWC_EHPC_MAC_STATS_TXAW`
- **Type**: parameter
- **Value**: `5` (complex function of `DWC_EHPC_MAC_STATS_PORTS` and `DWC_EHPC_MAC_STATS_PFC_16PRI`)
- **Values**: Integer range
- **Description**: Width of the address pins for the TX SRAM.

### `DWC_EHPC_MAC_STATS_RXAW`
- **Type**: parameter
- **Value**: `6` (complex function of `DWC_EHPC_MAC_STATS_PORTS` and `DWC_EHPC_MAC_STATS_PFC_16PRI`)
- **Values**: Integer range
- **Description**: Width of the address pins for the RX SRAM.

### `DWC_EHPC_MAC_STATS_PFC_PRIORITIES`
- **Type**: parameter
- **Value**: `8` (when `DWC_EHPC_MAC_STATS_PFC_16PRI==1`, then `16`)
- **Values**: Integer range
- **Description**: Number of PFC priorities supported

### `PCNT_RX`
- **Type**: parameter
- **Value**: `33` (when `DWC_EHPC_MAC_STATS_PFC_16PRI==1`, then `41`)
- **Values**: Integer range
- **Description**: Number of RX counters that increment 1 per event (i.e. w/o the 2 octet counters). Formula: (35-2-8+PFC=41)

### `PCNT_TX`
- **Type**: parameter
- **Value**: `24` (when `DWC_EHPC_MAC_STATS_PFC_16PRI==1`, then `32`)
- **Values**: Integer range
- **Description**: Number of TX counters that increment 1 per event (i.e. w/o the 2 octet counters). Formula: (26-2-8+PFC=32)

### `RSV_WIDTH` (localparam)
- **Type**: localparam
- **Value**: `PCNT_RX+16`
- **Description**: Number of bits for the rsv_stat. Add 16 bits for octets

### `TSV_WIDTH` (localparam)
- **Type**: localparam
- **Value**: `(PCNT_TX-1)+16`
- **Description**: Number of bits for the tsv_stat. Add 16 bits for octets. Subtract 1 because etherStatsPkts is generated internally

### `CAW` (localparam)
- **Type**: localparam
- **Value**: `6`
- **Description**: Number of bits to use for the capture memory. This is the log2 of the larger of the total number of counters in RX and TX

---

## Notes

- **Status**: "Commented out" means the define/parameter is not active by default and is commented in the source files
- **Enabled**: Indicates when a parameter/define is only relevant under certain conditions
- **Default values**: May be conditional based on other defines/parameters
- **Function of**: Indicates the value is calculated from other parameters/defines
- **BCM**: Basic Cell Modules - lower-level library components
- **SVA**: SystemVerilog Assertions - verification modules
- **BVM**: Basic Verification Modules - verification library components
- **Conditional defines**: Some defines are wrapped in `ifndef` blocks and have default values if not previously defined

---

*Generated from m20 component files*
*Component Version: 2.04a-ea00*
*Build ID: 1.1.4.1.TreProd_1*
# MD80 DWC Ethernet HSE Quad 1600GMAC Defines and Parameters - Complete List

This document consolidates **ALL** defines and parameters from the md80 component files:
- `mac_md80_dwc_ehpc_mac16_cc_constants.vh`
- `mac_md80_dwc_ehpc_mac16_pkg.sv`

---

## Table of Contents
1. [Simulation Options](#simulation-options)
2. [BCM Options](#bcm-options)
3. [DFF Synchronizers](#dff-synchronizers)
4. [Clock and Reset Options](#clock-and-reset-options)
5. [MAC Mode Configuration](#mac-mode-configuration)
6. [MAC 1600G Customer Configurable Options](#mac-1600g-customer-configurable-options)
7. [MAC 1600G Internal Options](#mac-1600g-internal-options)
8. [Register Reset Values](#register-reset-values)
9. [BCM Config Parameters](#bcm-config-parameters)
10. [MAC Statistics Add-on Parameters](#mac-statistics-add-on-parameters)
11. [Package Parameters - General Options](#package-parameters---general-options)
12. [Package Parameters - Transmit and Receive FIFO Configuration](#package-parameters---transmit-and-receive-fifo-configuration)
13. [Package Parameters - Register Reset Values](#package-parameters---register-reset-values)
14. [Package Parameters - Internal Parameters](#package-parameters---internal-parameters)

---

## Simulation Options

### `SNPS_ASSERT_ON`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: Always
- **Description**: Enable SVA assertions in the RTL for simulations

### `DWC_EHPC_MAC16_SVA_ENABLE`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: `0`
- **Description**: Enable MAC specific SVA assertions in the RTL for simulations

### `DWC_EHPC_SVA_ENABLE`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: `0`
- **Description**: Enable DWCLIB SVA assertions in the RTL for simulations

### `DWC_BCM_SNPS_ASSERT_ON`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: `0`
- **Description**: Enable BCM SVA assertions in the RTL for simulations

### `DWC_EHPC_SVA_CONTROL`
- **Type**: `define (conditional - defined via `ifndef)
- **Value**: `1'b1`
- **Description**: Global control for dynamically controlling SVA assertions in shared code

### `DWC_EHPC_MAC16_SVA_CONTROL`
- **Type**: `define (conditional - defined via `ifndef)
- **Value**: ``mac_md80_DWC_EHPC_SVA_CONTROL`
- **Description**: Project-specific control for dynamically controlling SVA assertions in shared code

---

## BCM Options

### `DWC_ETHER_HSE_BCM_PREFIX`
- **Type**: `define
- **Value**: `mac_md80_DWC_ether_hse`
- **Description**: Prefix for the DWC libraries to use. Once the coreTools scripts are created this needs to be replaced by the project name, dwc_ehpc_mac16, or whatever prefix is selected. Default in RTL should be DWC_ether_hse

### `DWC_ETHER_HSE_BCM_INST_NAME(prefix,bcm)`
- **Type**: `define macro function
- **Value**: `prefix``_``bcm`
- **Description**: Macro to name the BCM instances. Necessary to have it here if the project instantiates BCM libraries directly without using the dwclib components.

---

## DFF Synchronizers

### `DWC_EHPC_MAC16_F_SYNC_TYPE__REF_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: Synchronizer stages for signals going into the ref_clk domain. Options: 0: no synchronizer, 1: 2-stage negedge-posedge, 2: 2-stage all posedge, 3: 3-stage all posedge, 4: 4-stage all posedge

### `DWC_EHPC_MAC16_F_SYNC_TYPE__FF_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: Synchronizer stages for signals going into the ff_clk domain. Options: 0: no synchronizer, 1: 2-stage negedge-posedge, 2: 2-stage all posedge, 3: 3-stage all posedge, 4: 4-stage all posedge

### `DWC_EHPC_MAC16_F_SYNC_TYPE__REG_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: Synchronizer stages for signals going into the reg_clk domain. Options: 0: no synchronizer, 1: 2-stage negedge-posedge, 2: 2-stage all posedge, 3: 3-stage all posedge, 4: 4-stage all posedge

### `DWC_EHPC_MAC16_F_SYNC_TYPE__FIFO_REF_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: Synchronizer stages for signals in tx fifo and rx fifo going into the ref_clk domain. Options: 0: no synchronizer, 1: 2-stage negedge-posedge, 2: 2-stage all posedge, 3: 3-stage all posedge, 4: 4-stage all posedge

### `DWC_EHPC_MAC16_F_SYNC_TYPE__FIFO_FF_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: Synchronizer stages for signals in tx_fifo and rx_fifo going into the ff_clk domain. Options: 0: no synchronizer, 1: 2-stage negedge-posedge, 2: 2-stage all posedge, 3: 3-stage all posedge, 4: 4-stage all posedge

---

## Clock and Reset Options

### `SET_RESET_ASYNC`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When declared the all the hardware resets are asynchronous. Otherwise they are synchronous.

### `CLK_RST_F(clk, rst)`
- **Type**: `define macro function
- **Value**: `posedge clk or posedge rst`
- **Description**: Functional macro to use as sensitivity list for the processes that instantiate flip-flops. Asynchronous reset, sensibility on both clk and rst.

---

## MAC Mode Configuration

### `DWC_EHPC_MAC16_QUAD_EN`
- **Type**: `define
- **Value**: `(default)` = Disable
- **Values**: Disable (0), Enable (1)
- **Description**: If Enable Core configured to Quad1600G else to Dual800G.

---

## MAC 1600G Customer Configurable Options

### `DWC_EHPC_MAC16_SYNC_FFIF`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: Defines a synchronous FIFO interface to the system such that the ff_clk and ref_clk have the same clock source

### `DWC_EHPC_MAC16_STAT_EN`
- **Type**: `define
- **Value**: `defined` (default: `0`)
- **Values**: `0`, `1`
- **Description**: Instantiate the internal MAC statistics Addon when enabled.

### `DWC_EHPC_MAC16_ISTAT`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When enabled the Internal Addon Statistics is instantiated

### `DWC_EHPC_MAC16_EXT_STATS`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC16_ISTAT==1 ? 0 : 1`)
- **Values**: `0`, `1`
- **Description**: When this feature is enabled the MAC instantiates the rsv_stat and tsv_stat pins to provide per-frame statistics at the top-level. This option can be enabled together when the internal statistics counters. This must be enabled if the internal statistics counters are not instantiated.

### `DWC_EHPC_MAC16_FRM_STATS_XSYNC`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC16_SYNC_FFIF == 0 && DWC_EHPC_MAC16_EXT_STATS == 1`)
- **Values**: `0`, `1`
- **Description**: Instantiates a synchronizer FIFO for the per-frame statistics to the ff_clk domain (tsv_stat and rsv_stat)

### `DWC_EHPC_MAC16_PFC_STATS_XSYNC`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Instantiates a synchronizer for the PFC Xon and Xoff statistics (tsv_<xoff/xon>_stb and rsv_<xoff/xon>_stb)

### `DWC_EHPC_MAC16_MAC_MODE_XSYNC`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: Synchronize c_mac_mode_i and st_mac_mode_o to ff_clk when set. Otherwise these signals are synchronous to ref_clk

### `DWC_EHPC_MAC16_1STEP`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: Enable support for 1-step mode when defined

### `DWC_EHPC_MAC16_TXPAUSE`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Enable support for TX PAUSE/PFC frames generation

### `DWC_EHPC_MAC16_TXPAUSE_PFC_LP`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Enable support for Link pause emulation in PFC mode.

### `DWC_EHPC_MAC16_RXPAUSE`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Enable support for RX PAUSE/PFC frames decoding

### `DWC_EHPC_MAC16_PAUSE`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Either RX PAUSE or TX PAUSE functionality is enabled

### `DWC_EHPC_MAC16_USER_PREAMBLE`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Enable Custom-Preamble Transmission and Reception. When defined the pins ff<X>_tx_preamble and ff<X>_rx_preamble are present

### `DWC_EHPC_MAC16_PFC_16PRIO`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: Enables support for 16-priorities when this macro is enabled. When macro is disabled Supports 8-priorities

### `DWC_EHPC_MAC16_FF_LOOPBACK`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Enables the instantiation of the RX to TX loopback at the FIFO interface

### `DWC_EHPC_MAC16_RX_TS_WIDTH`
- **Type**: `define
- **Value**: `64`
- **Values**: `32`, ..., `64`
- **Description**: Width for the receive timestamp captured by the MAC and frc_rx input

### `DWC_EHPC_MAC16_TX_TS_WIDTH`
- **Type**: `define
- **Value**: `64`
- **Values**: `32`, ..., `64`
- **Description**: Width for the transmit timestamp captured by the MAC and frc_tx input

### `DWC_EHPC_MAC16_TX_RX_TS_WIDTH`
- **Type**: `define
- **Value**: `32`
- **Values**: `30`, `32`
- **Description**: Width for the receive timestamp passed over through the transmit interface. This is used for the 1-step operations to calculate the correction field

### `DWC_EHPC_MAC16_TX_TS_2SID_WIDTH`
- **Type**: `define
- **Value**: `4`
- **Values**: `4`, ..., `16`
- **Description**: Width of the ID field for the identification of timestamps.

### `DWC_EHPC_MAC16_TX_TS_OFS_WIDTH`
- **Type**: `define
- **Value**: `8`
- **Values**: `8`, ..., `10`
- **Description**: Width for the offset field for 1-step operations

### `DWC_EHPC_MAC16_TXF_DEPTH`
- **Type**: `define
- **Value**: `16`
- **Values**: `8`, `10`, `12`, `14`, `16`, `18`, `20`, `22`, `24`, `26`, `28`, `30`, `32`, `48`, `64`
- **Description**: Transmit FIFO Logical Depth. The physical memory depth matches the logical depth.

### `DWC_EHPC_MAC16_RXF_DEPTH`
- **Type**: `define
- **Value**: `18`
- **Values**: `4`, `8`, `10`, `12`, `14`, `16`, `18`, `20`, `22`, `24`, `26`, `28`, `30`, `32`, `48`, `64`
- **Description**: Receive FIFO Logical Depth. NOTE: When the FIFO interface is asynchronous the physical memory depth when the depth is not a power-of-2 is 2 more entries. For example, setting the depth to 20 requires an SRAM with 22 entries. When the interface is synchronous the physical memory depth matches the value of this parameter.

### `DWC_EHPC_MAC16_TXF_RDY_LEVEL`
- **Type**: `define
- **Value**: `4`
- **Values**: `4`, ..., `8`
- **Description**: Threshold for ff_tx_rdy deassertion. ff_tx_rdy deasserts when the FIFO has less than or equal than this many entries

---

## MAC 1600G Internal Options

### `DWC_EHPC_MAC16_TXDRAM_WIFC_REG`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Register the write interface to the TX FIFO RAM

### `DWC_EHPC_MAC16_OS_BYPASS_FROM_REGISTER`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When defined, the output of one step module comes from a register and when one step is disabled, the latency through the module is one cycle. When undefined, the output of one step module comes from a mux between one step pipeline and the input, making the latency through the module as 0 when one step is disabled.

### `DWC_EHPC_MAC16_TX_CRC_OUTPUT_REG`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When defined, a pipeline staged is added in the transmit data path after the CRC generator. This eases timing, but may be removed in fast processes to reduce the latency by 1 ns and the area by ~1400 flops

---

## Register Reset Values

### `DWC_EHPC_MAC16_R_CORE_ID_RST`
- **Type**: `define
- **Value**: `32'h49303731`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Core-ID for this MAC core

### `DWC_EHPC_MAC16_R_VER_NUMBER_RST`
- **Type**: `define
- **Value**: `32'h30313032`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Version Number of the generated package

### `DWC_EHPC_MAC16_R_VER_TYPE_RST`
- **Type**: `define
- **Value**: `32'h65613031`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Version Type of the generated package

### `DWC_EHPC_MAC16_R_CORE_TS_HHMM_RST`
- **Type**: `define
- **Value**: `32'h31373537`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Timestamp when the RTL was generated in HHMM

### `DWC_EHPC_MAC16_R_CORE_TS_MMDD_RST`
- **Type**: `define
- **Value**: `32'h31323136`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Date when the RTL was generated in MMDD

### `DWC_EHPC_MAC16_R_CORE_TS_YYYY_RST`
- **Type**: `define
- **Value**: `32'h32303235`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Year when the RTL was generated in YYYY

---

## BCM Config Parameters

### `RM_BCM00_NAND`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm00_nand.sv will be enable/present in the design.

### `RM_BCM00_AND`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm00_and.sv will be enable/present in the design.

### `RM_BCM21`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm21.sv will be enable/present in the design.

### `RM_BCM22`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm22.sv and DWC_ether_hse_bcm22_syncreset.sv will be enable/present in the design.

### `RM_BCM23`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm23.sv

### `RM_BCM25`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm25.sv

### `RM_BCM26`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm26.sv will be enable/present in the design.

### `RM_BCM02_CDC`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm02_cdc.sv will be enable/present in the design.

### `RM_BCM03`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm03.sv will be enable/present in the design.

### `RM_BCM05`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC16_SYNC_FFIF == 1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm05.sv will be enable/present in the design.

### `RM_BCM06`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm06.sv will be enable/present in the design.

### `RM_BCM07`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC16_SYNC_FFIF == 1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm07.sv will be enable/present in the design.

### `RM_BCM24`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC16_SYNC_FFIF == 1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm24.sv will be enable/present in the design.

### `RM_BCM57`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm57.sv will be enable/present in the design.

### `RM_BCM58`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm58.sv will be enable/present in the design.

### `RM_BVM02`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bvm02.sv will be enable/present in the design.

### `RM_SVA01`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva01.sv will be enable/present in the design.

### `RM_SVA02`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva02.sv will be enable/present in the design.

### `RM_SVA03`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva03.sv will be enable/present in the design.

### `RM_SVA04`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva04.sv will be enable/present in the design.

### `RM_SVA05`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva05.sv will be enable/present in the design.

### `RM_SVA06`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva06.sv will be enable/present in the design.

### `RM_SVA07`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva07.sv will be enable/present in the design.

### `RM_SVA08`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva08.sv will be enable/present in the design.

### `RM_SVA12_B`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva12_b.sv will be enable/present in the design.

### `RM_SVA12_C`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva12_c.sv will be enable/present in the design.

---

## MAC Statistics Add-on Parameters

### `DWC_EHPC_MAC_STATS_SVA_CONTROL`
- **Type**: `define (conditional)
- **Value**: ``mac_md80_DWC_EHPC_SVA_CONTROL`
- **Description**: Project-specific control for dynamically controlling SVA assertions in shared code

### `DWC_EHPC_MAC_STATS_SVA_ENABLE`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: `0`
- **Description**: Enable MAC specific SVA assertions in the RTL for simulations

### `DWC_EHPC_MAC_STATS_F_SYNC_TYPE__REF_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: Synchronizer stages in Statistics Addon for signals going into the ref_clk domain

### `DWC_EHPC_MAC_STATS_F_SYNC_TYPE__REG_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: Synchronizer stages in Statistics Addon for signals going into the reg domain

### `DWC_EHPC_MAC_STATS_PORTS`
- **Type**: `define
- **Value**: `2`
- **Values**: `1`, `2`, `3`, `4`, `8`
- **Description**: Number of MAC statistics channels.

### `DWC_EHPC_MAC_STATS_PORT0`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 0 is present

### `DWC_EHPC_MAC_STATS_PORT1`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 1 is present

### `DWC_EHPC_MAC_STATS_PORT2`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS>=3`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 2 is present

### `DWC_EHPC_MAC_STATS_PORT3`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS>=4`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 3 is present

### `DWC_EHPC_MAC_STATS_PORT4`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS>=8`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 4 is present

### `DWC_EHPC_MAC_STATS_PORT5`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS>=8`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 5 is present

### `DWC_EHPC_MAC_STATS_PORT6`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS>=8`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 6 is present

### `DWC_EHPC_MAC_STATS_PORT7`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_MAC_STATS_PORTS>=8`)
- **Values**: `0`, `1`
- **Description**: MAC statistics port 7 is present

### `DWC_EHPC_MAC_STATS_PFC_16PRI`
- **Type**: `define
- **Value**: `0`
- **Values**: Integer range
- **Description**: Select to support 16 PFC CBFC statistic counters. When disabled only 8 CBFC statistic counters are supported.

### `DWC_EHPC_MAC_STATS_CNT_SATURATE`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When enabled the MAC Statistics counters support a saturation option. This requires additional logic. The saturation option can be enabled and disabled via a configuration register

### `DWC_EHPC_MAC_STATS_HOST_IF_REGISTER`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Set to 1 to add registers to register the reg_sts* interface input and output pins.

### `DWC_EHPC_MAC16_JIRA_P80001562_786216`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: Disable bug fix for Jira P80001562-786216

### `DWC_EHPC_MAC16_JIRA_P80001562_787630`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: Disable bug fix for Jira P80001562-787630

### `DWC_EHPC_MAC16_JIRA_P80001562_789392`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: Disable bug fix for Jira P80001562-789392

---

## Package Parameters - General Options

### `PFC_PRIORITIES`
- **Type**: parameter
- **Value**: `8`
- **Description**: Number of PFC priorities supported

### `RX_TS_WIDTH`
- **Type**: parameter
- **Value**: `64`
- **Description**: Width for the receive timestamp captured by the MAC and frc_rx input

### `TX_TS_WIDTH`
- **Type**: parameter
- **Value**: `64`
- **Description**: Width for the transmit timestamp captured by the MAC and frc_tx input

### `TX_RX_TS_WIDTH`
- **Type**: parameter
- **Value**: `32`
- **Description**: Width for the receive timestamp passed over through the transmit interface. This is used for the 1-step operations to calculate the correction field

### `TX_TS_2SID_WIDTH`
- **Type**: parameter
- **Value**: `4`
- **Description**: Width of the ID field for the identification of timestamps.

### `TX_TS_OFS_WIDTH`
- **Type**: parameter
- **Value**: `8`
- **Description**: Width for the offset field for 1-step operations

### `TX_TS_ID_WIDTH`
- **Type**: parameter
- **Value**: `4`
- **Description**: Bits for the frame identifier and one-step frame update control.

### `FF_RX_ERR_STAT_WIDTH`
- **Type**: parameter
- **Value**: `9`
- **Description**: Bits for the ff_rx_err_stat signal. Must match the width of the structure $bits(ff_rx_err_stat_t)

---

## Package Parameters - Transmit and Receive FIFO Configuration

### `TXF_DEPTH`
- **Type**: parameter
- **Value**: `16`
- **Description**: Transmit FIFO memory depth

### `TXF_ADDR`
- **Type**: parameter
- **Value**: `4`
- **Description**: Transmit FIFO memory address bus width

### `TXF_MOD`
- **Type**: parameter
- **Value**: `6`
- **Description**: Bits for the modulo signal in the TX FIFO interface

### `TXF_WIDTH`
- **Type**: parameter
- **Value**: `582`
- **Description**: Bits for the data input/output in the TX FIFO Memory

### `TXF_RDY_LEVEL`
- **Type**: parameter
- **Value**: `4`
- **Description**: Threshold for ff_tx_rdy deassertion. ff_tx_rdy deasserts when the FIFO has less than or equal than this many entries

### `RXF_DEPTH`
- **Type**: parameter
- **Value**: `18`
- **Description**: Receive FIFO memory Logical Depth.

### `RXF_PDEPTH`
- **Type**: parameter
- **Value**: `20`
- **Description**: Receive FIFO memory Physical Depth. The depth depends on the Logical depth as this FIFO is implemented using BCM07 when the FIFO interface is asynchronous.

### `RXF_ADDR`
- **Type**: parameter
- **Value**: `5`
- **Description**: Receive FIFO memory address bus width. The physical memory for non-power-of-2 depths is DEPTH+2 for even logical depths and DEPTH+1 for odd logical depths

### `RXF_MOD`
- **Type**: parameter
- **Value**: `6`
- **Description**: Bits for the modulo signal in the RX FIFO interface

### `RXF_WIDTH`
- **Type**: parameter
- **Value**: `646`
- **Description**: Bits for the data input/output in the RX FIFO Memory

---

## Package Parameters - Register Reset Values

### `R_MAC_MODE__MODE__RST_P`
- **Type**: parameter
- **Value**: `4'h0`
- **Values**: 1600G (0x0), 2x800G (0x5), 4x400G (0xf)
- **Description**: Reset value for the MAC_MODE.mode field

### `R_MAC_MODE__EXT__RST_P`
- **Type**: parameter
- **Value**: `0`
- **Values**: Internal Configuration (0), External Configuration (1)
- **Description**: Reset value for MAC_MODE.mac_mode_ext field

---

## Package Parameters - Internal Parameters

### `GLB_PORTS`
- **Type**: localparam
- **Value**: `2`
- **Description**: Number of ports supported by the MAC

### `MAC_MODE_WIDTH`
- **Type**: parameter
- **Value**: `1`
- **Description**: Width of c_mac_mode_i depending on QUAD1600G, DUAL800G mode

### `GLB_PORTS_BITS`
- **Type**: localparam
- **Value**: `$clog2(GLB_PORTS)`
- **Description**: Number bits to address GLB_PORTS

### `GLB_CHS`
- **Type**: localparam
- **Value**: `GLB_PORTS`
- **Description**: Number of RS channels. Same as number of ports for this MAC

### `GLB_CHS_BITS`
- **Type**: localparam
- **Value**: `$clog2(GLB_CHS)`
- **Description**: Number bits to address GLB_CHS

### `GLB_CH_BLKS`
- **Type**: localparam
- **Value**: `5`
- **Description**: Number of 64-bit blocks per RS channel

### `GLB_CH_BLKS_BITS`
- **Type**: localparam
- **Value**: `$clog2(GLB_CH_BLKS)`
- **Description**: Number bits to address a block inside a channel

### `GLB_SEGS`
- **Type**: localparam
- **Value**: `GLB_PORTS`
- **Description**: Number of FIFO segments. Same as number of ports and channels for this MAC

### `GLB_SEGS_BITS`
- **Type**: localparam
- **Value**: `$clog2(GLB_SEGS)`
- **Description**: Number bits to address GLB_SEGS

### `GLB_SEG_BLKS`
- **Type**: localparam
- **Value**: `8`
- **Description**: Number of 64-bit blocks per FIFO segment (excluding the preamble

### `GLB_SEG_BLKS_BITS`
- **Type**: localparam
- **Value**: `$clog2(GLB_SEG_BLKS)`
- **Description**: Number bits to address a block inside a segment

### `TXF_FDWIDTH`
- **Type**: parameter
- **Value**: `3`
- **Description**: Bits for the sop/eop/err in the TX FIFO flop

### `RXF_FDWIDTH`
- **Type**: parameter
- **Value**: `4`
- **Description**: Bits for the sop/eop in the RX FIFO flop

### `IPG_BLKS_BITS`
- **Type**: localparam
- **Value**: `$clog2(2+7)`
- **Description**: Bits for the number of 8-byte IPG blocks after a frame. The maximum extra IPG supported is 7 due to limitations in TX Controller.

### `TX_DATA_IPG_BITS`
- **Type**: localparam
- **Value**: `$clog2(GLB_SEG_BLKS+1+2+7)`
- **Description**: Segment blocks, +1 for preamble, +2 for DIC, +7 for extra IPG

### `HOST_IF_REGISTER`
- **Type**: localparam
- **Value**: `1`
- **Description**: Set to 1 to add registers to register the reg_* interface input pins

### `HOST_SYS_FIRST_REG`
- **Type**: localparam
- **Value**: `32'h 020`
- **Description**: First register in system domain (defining range).

### `HOST_SYS_LAST_REG`
- **Type**: localparam
- **Value**: `32'h 0FF`
- **Description**: Last register in system domain (defining range).

### `TXF_LWIDTH`
- **Type**: localparam
- **Value**: `$clog2(TXF_DEPTH+4+1)`
- **Description**: Bits for the FIFO level indication and eop count

### `XBAR_D_BITS`
- **Type**: localparam
- **Value**: `$clog2(GLB_SEGS*9)`
- **Description**: Crossbar data bits

### `R_MAC_MODE_RST_P`
- **Type**: localparam
- **Value**: `R_MAC_MODE__MODE__RST_P | (R_MAC_MODE__EXT__RST_P << 4)`
- **Description**: Combined MAC mode reset value

### `DWC_EHPC_MAC16_R_IP_CONFIG_RST_P`
- **Type**: localparam
- **Value**: `0`
- **Description**: Dummy parameter. Only used to generate the object for RCE

### `R_COMMAND_CONFIG_RST_P`
- **Type**: localparam
- **Value**: `{GLB_PORTS{32'h 0000_0000}}`
- **Description**: Reset value for the Command Config Register

### `R_MAC_ADDR_RST_P`
- **Type**: localparam
- **Value**: `{GLB_PORTS{48'h 0000_0000_0000}}`
- **Description**: Reset value for the MAC Address register

### `R_FRM_LENGTH_RST_P`
- **Type**: localparam
- **Value**: `{GLB_PORTS{32'h 07D0_07D0}}`
- **Description**: Reset value for the Frame Length register

### `R_TX_FIFO_SECTION_RST_P`
- **Type**: localparam
- **Value**: `{GLB_PORTS{32'h 0000_0008}}`
- **Description**: Reset value for the TX FIFO section reset register

### `R_TX_IPG_RST_P`
- **Type**: localparam
- **Value**: `{GLB_PORTS{32'h 4FFF_0000}}`
- **Description**: Reset value for the TX IPG compensation register. 0x5000 = 20480

### `R_PAUSE_Q_RST_P`
- **Type**: localparam
- **Value**: `{GLB_PORTS{16'h 0000}}`
- **Description**: Reset value for the PAUSE Quanta register values

### `R_PAUSE_T_RST_P`
- **Type**: localparam
- **Value**: `{GLB_PORTS{16'h 0000}}`
- **Description**: Reset value for the PAUSE Quanta threshold register values

### `R_XIF_MODE_RST_P`
- **Type**: localparam
- **Value**: `{GLB_PORTS{32'h 0000_0000}}`
- **Description**: Reset value for the XIF Mode register

### `R_MISC_CONTROL_RST_P`
- **Type**: localparam
- **Value**: `{GLB_PORTS{32'h 0000_0000}}`
- **Description**: Reset value for the Misc. Control register

### `R_RS_CONTROL_RST_P`
- **Type**: localparam
- **Value**: `{GLB_PORTS{32'h 0000_0000}}`
- **Description**: Reset value for the RS Control register

### `R_CRC_INV_MASK_RST_P`
- **Type**: localparam
- **Value**: `{GLB_PORTS{32'h FFFF_FFFF}}`
- **Description**: Reset value for the CRC Inversion mask register

### `TX_FIFO_SECT_BITS`
- **Type**: localparam
- **Value**: `$clog2(GLB_PORTS*TXF_DEPTH+1)`
- **Description**: Width for the section levels of the TX FIFO

---
# TDM DWC Ethernet HSE MAC TDM Defines and Parameters - Complete List

This document consolidates **ALL** defines and parameters from the tdm component files:
- `tdm_DWC_ether_hse_mac_tdm_cc_constants.vh`
- `tdm_DWC_ether_hse_mac_tdm_pkg.sv`

---

## Table of Contents
1. [Clock and Reset Options](#clock-and-reset-options)
2. [TDM Options](#tdm-options)
3. [Package Parameters - General Options](#package-parameters---general-options)

---

## Clock and Reset Options

### `SET_RESET_ASYNC`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When declared the all the hardware resets are asynchronous. Otherwise they are synchronous.

### `CLK_RST_F(clk, rst)`
- **Type**: `define macro function
- **Value**: `posedge clk or posedge rst`
- **Description**: Functional macro to use as sensitivity list for the processes that instantiate flip-flops. Asynchronous reset, sensibility on both clk and rst.

---

## TDM Options

### `DWC_ETHER_HSE_TDM_PAUSE_PFC_TOP`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0`
- **Description**: PFC Interface support at the TDM

---

## Package Parameters - General Options

### `TDM_MOP_WD`
- **Type**: parameter
- **Value**: `3`
- **Description**: Number of bits to represent the Modes of operation port width

### `TDM_TX_STICH_CYC_WD`
- **Type**: parameter
- **Value**: `3`
- **Description**: Number of bits to represent the wait cycle width

### `TDM_PORTS`
- **Type**: parameter
- **Value**: `4`
- **Description**: To represent TDM ports supported

### `TDM_PORT_WD`
- **Type**: parameter
- **Value**: `2`
- **Description**: Port select width.

### `TDM_FF_DATA_WD`
- **Type**: parameter
- **Value**: `1024`
- **Description**: TDM Transmit data width

### `TDM_FF_MOD_WD`
- **Type**: parameter
- **Value**: `7`
- **Description**: TDM End word modulo width

### `TDM_SOP_SIDE_WD`
- **Type**: parameter
- **Value**: `3`
- **Description**: TDM SOP side band signals width

### `TDM_EOP_SIDE_WD`
- **Type**: parameter
- **Value**: `4`
- **Description**: TDM EOP side band signals width

### `MAC_SOP_SIDE_WD`
- **Type**: parameter
- **Value**: `16`
- **Description**: MAC SOP side band signals width

### `MAC_EOP_SIDE_WD`
- **Type**: parameter
- **Value**: `11`
- **Description**: MAC EOP side band signals width

### `MAC_FF_DATA_WD`
- **Type**: parameter
- **Value**: `512`
- **Description**: MAC FIFO data width

### `MAC_FF_MOD_WD`
- **Type**: parameter
- **Value**: `6`
- **Description**: MAC End word modulo width

### `TDM_PFC_PRIORITIES`
- **Type**: parameter
- **Value**: `8`
- **Description**: InterfaceLink PFC_PRIORITIES Width

---
# UEC_CTLOS0 DWC Ethernet HSE UEC CtlOS Defines and Parameters - Complete List

This document consolidates **ALL** defines and parameters from the uec_ctlos0 component files:
- `mac_uec_ctlos0_DWC_ether_hse_uec_ctlos_cc_constants.svh`
- `mac_uec_ctlos0_DWC_ether_hse_uec_ctlos_pkg.sv`

---

## Table of Contents
1. [Simulation Options](#simulation-options)
2. [BCM Options](#bcm-options)
3. [DFF Synchronizers](#dff-synchronizers)
4. [Verification Options](#verification-options)
5. [Clock and Reset Options](#clock-and-reset-options)
6. [CTOS Parameters](#ctos-parameters)
7. [Register Reset Values](#register-reset-values)
8. [Package Parameters - General Options](#package-parameters---general-options)

---

## Simulation Options

### `SNPS_ASSERT_ON`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0`
- **Description**: Enable SVA assertions in the RTL for simulations

### `DWC_EHPC_UEC_CTLOS_SVA_ENABLE`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: `0`
- **Description**: Enable MAC specific SVA assertions in the RTL for simulations

### `DWC_EHPC_SVA_ENABLE`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: `0`
- **Description**: Enable DWCLIB SVA assertions in the RTL for simulations

### `DWC_BCM_SNPS_ASSERT_ON`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: `0`
- **Description**: Enable BCM SVA assertions in the RTL for simulations

### `DWC_EHPC_SVA_CONTROL`
- **Type**: `define
- **Value**: `1'b1`
- **Description**: Global control for dynamically controlling SVA assertions in shared code

### `DWC_EHPC_UEC_CTLOS_SVA_CONTROL`
- **Type**: `define
- **Value**: ``mac_uec_ctlos0_DWC_EHPC_SVA_CONTROL`
- **Description**: Project-specific control for dynamically controlling SVA assertions in shared code

---

## BCM Options

### `DWC_ETHER_HSE_BCM_PREFIX`
- **Type**: `define
- **Value**: `mac_uec_ctlos0_DWC_ether_hse_uec_ctlos`
- **Description**: Prefix for the DWC libraries to use. Once the coreTools scripts are created this needs to be replaced by the project name, dwc_ehpc_mac16, or whatever prefix is selected. Default in RTL should be DWC_ether_hse

### `DWC_ETHER_HSE_BCM_INST_NAME(prefix,bcm)`
- **Type**: `define macro function
- **Value**: `prefix``_``bcm`
- **Description**: Macro to name the BCM instances. Necessary to have it here if the project instantiates BCM libraries directly without using the dwclib components.

---

## DFF Synchronizers

### `DWC_EHPC_UEC_CTLOS_F_SYNC_TYPE__PCS_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: F_SYNC_TYPE for BCM synchronizer for instances going to the target pcs_clk domain. Options: 0: no synchronizer, 1: 2-stage negedge-posedge, 2: 2-stage all posedge, 3: 3-stage all posedge, 4: 4-stage all posedge

### `DWC_EHPC_UEC_CTLOS_F_SYNC_TYPE__FF_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: F_SYNC_TYPE for BCM synchronizer for instances going to the target ff_clk domain. Options: 0: no synchronizer, 1: 2-stage negedge-posedge, 2: 2-stage all posedge, 3: 3-stage all posedge, 4: 4-stage all posedge

### `DWC_EHPC_UEC_CTLOS_F_SYNC_TYPE__REG_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: F_SYNC_TYPE for BCM synchronizer for instances going to the target reg_clk domain. Options: 0: no synchronizer, 1: 2-stage negedge-posedge, 2: 2-stage all posedge, 3: 3-stage all posedge, 4: 4-stage all posedge

---

## Verification Options

### `DWC_EHPC_UEC_CTLOS_VERIF_EN`
- **Type**: `define
- **Value**: `1`
- **Description**: Verification enable

---

## Clock and Reset Options

### `SET_RESET_ASYNC`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Enable this option to enable asynchronous resets to all DFFs. When cleared all reset input pins are synchronous.

### `CLK_RST_F(clk, rst)`
- **Type**: `define macro function
- **Value**: `posedge clk or posedge rst`
- **Description**: Functional macro to use as sensitivity list for the processes that instantiate flip-flops. Asynchronous reset, sensibility on both clk and rst.

---

## CTOS Parameters

### `DWC_EHPC_UEC_CTLOS_PORTS`
- **Type**: `define
- **Value**: `2`
- **Values**: `1`, `2`, `4`
- **Description**: Number of ports to be supported by the CtlOS function

### `DWC_EHPC_UEC_CTLOS_PORT0`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 0 is present

### `DWC_EHPC_UEC_CTLOS_PORT1`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 1 is present

### `DWC_EHPC_UEC_CTLOS_PORT2`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_UEC_CTLOS_PORTS>2 ? 1 : 0`)
- **Values**: `0`, `1`
- **Description**: Port 2 is present

### `DWC_EHPC_UEC_CTLOS_PORT3`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_UEC_CTLOS_PORTS>3 ? 1 : 0`)
- **Values**: `0`, `1`
- **Description**: Port 3 is present

### `DWC_EHPC_UEC_CTLOS_PORTS_EQ1`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_UEC_CTLOS_PORTS==1 ? 1 : 0`)
- **Values**: `0`, `1`
- **Description**: Port Number is 1

### `DWC_EHPC_UEC_CTLOS_PORTS_EQ2`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port Number is 2

### `DWC_EHPC_UEC_CTLOS_PORTS_LG2`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port Number is larger or equal than 2

### `DWC_EHPC_UEC_CTLOS_PORTS_EQ4`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_UEC_CTLOS_PORTS==4 ? 1 : 0`)
- **Values**: `0`, `1`
- **Description**: Port Number is 4

### `DWC_EHPC_UEC_CTLOS_MII_BLKS`
- **Type**: `define
- **Value**: `5`
- **Values**: `2`, `4`, `5`, `8`, `16`
- **Description**: Number of MII Blocks to be supported per port

### `DWC_EHPC_UEC_CTLOS_TXDVAL_LATENCY`
- **Type**: `define
- **Value**: `2`
- **Values**: `0`, ..., `16`
- **Description**: Specifies the latency between mii_txclk_ena and mii_txdval, not used when txdval_ena is zero

### `DWC_EHPC_UEC_CTLOS_TXDVAL_LATENCY_EQ0`
- **Type**: `define
- **Value**: `(default)` = `0` (when `DWC_EHPC_UEC_CTLOS_TXDVAL_LATENCY==0 ? 1 : 0`)
- **Values**: `0`, `1`
- **Description**: Specifies the latency between is mii_txclk_ena and mii_txdval is zero

### `DWC_EHPC_UEC_CTLOS_CBFC_SUPPORT`
- **Type**: `define
- **Value**: `defined` (default: Not Support)
- **Values**: Not Support (0), Support (1)
- **Description**: Determines whether CBFC is supported

### `DWC_EHPC_UEC_CTLOS_ROUNDTRIP_TIME_SUPPORT`
- **Type**: `define
- **Value**: `defined` (default: Not Support)
- **Values**: Not Support (0), Support (1)
- **Description**: Determines whether RoundTripTime is supported

### `DWC_EHPC_UEC_CTLOS_STATS_SUPPORT`
- **Type**: `define
- **Value**: `defined` (default: Not Support)
- **Values**: Not Support (0), Support (1)
- **Description**: Determines whether Transmit and Receive Statistics is supported

### `DWC_EHPC_UEC_CTLOS_FFCLK_CDC_FIFOS`
- **Type**: `define
- **Value**: `defined` (default: Not Support)
- **Values**: Not Support (0), Support (1)
- **Description**: Determines whether CDC FIFOs are instantiated at the LLR and CBFC controllers.

### `DWC_EHPC_UEC_CTLOS_FFCLK_TX_CDC_FIFO_DEPTH`
- **Type**: `define
- **Value**: `8`
- **Values**: Integer range
- **Enabled**: When `DWC_EHPC_UEC_CTLOS_FFCLK_CDC_FIFOS`
- **Description**: Tx CDC FIFO Depth of LLR and CBFC Tx interfaces when FFCLK CDC FIFO exists.

### `DWC_EHPC_UEC_CTLOS_FFCLK_RX_CDC_FIFO_DEPTH`
- **Type**: `define
- **Value**: `8`
- **Values**: Integer range
- **Enabled**: When `DWC_EHPC_UEC_CTLOS_FFCLK_CDC_FIFOS`
- **Description**: Rx CDC FIFO Depth of LLR and CBFC Rx interfaces when FFCLK CDC FIFO exists.

### `DWC_EHPC_UEC_CTLOS_PORT_GANGING`
- **Type**: `define
- **Value**: `defined` (default: Not Support)
- **Values**: Not Support (0), Support (1)
- **Description**: Determines whether port ganging is supported

### `DWC_EHPC_UEC_CTLOS_HALF_WIDTH`
- **Type**: `define
- **Value**: `(default)` = Not Support
- **Values**: Not Support (0), Support (1)
- **Description**: Determines whether half-width is supported

### `DWC_EHPC_UEC_CTLOS_MAC_MII_REG_IO`
- **Type**: `define
- **Value**: `0`
- **Values**: Not Registered (0), Registered (1)
- **Description**: MAC MII interfaces register input and output, not include the txclk_ena

### `DWC_EHPC_UEC_CTLOS_MAC_MII_TXCLK_ENA_REG_IO`
- **Type**: `define
- **Value**: `0`
- **Values**: Not Registered (0), Registered (1)
- **Description**: MAC MII txclk_ena interfaces register out

### `DWC_EHPC_UEC_CTLOS_PCS_MII_REG_IO`
- **Type**: `define
- **Value**: `1`
- **Values**: Not Registered (0), Registered (1)
- **Description**: PCS MII interfaces register input and output, not include the txclk_ena

### `DWC_EHPC_UEC_CTLOS_PCS_MII_TXCLK_ENA_REG_IO`
- **Type**: `define
- **Value**: `1`
- **Values**: Not Registered (0), Registered (1)
- **Description**: PCS MII txclk_ena interfaces register in

### `DWC_EHPC_UEC_CTLOS_TX_CROSSBAR_REG_IO`
- **Type**: `define
- **Value**: `1`
- **Values**: Not Registered (0), Registered (1)
- **Description**: Tx CrossBar interfaces register in/out

### `DWC_EHPC_UEC_CTLOS_TX_SHIFTER_REG_IO`
- **Type**: `define
- **Value**: `1`
- **Values**: Not Registered (0), Registered (1)
- **Description**: Tx Shifter interfaces register in/out

### `DWC_EHPC_UEC_CTLOS_RX_SHIFTER_REG_IO`
- **Type**: `define
- **Value**: `1`
- **Values**: Not Registered (0), Registered (1)
- **Description**: Rx Shifter interfaces register in/out

### `DWC_EHPC_UEC_CTLOS_RX_CROSSBAR_REG_IO`
- **Type**: `define
- **Value**: `1`
- **Values**: Not Registered (0), Registered (1)
- **Description**: Rx CrossBar interfaces register in/out

### `DWC_EHPC_UEC_CTLOS_LLR_REG_IO`
- **Type**: `define
- **Value**: `1`
- **Values**: Not Registered (0), Registered (1)
- **Description**: LLR register in/out

### `DWC_EHPC_UEC_CTLOS_CBFC_REG_IO`
- **Type**: `define
- **Value**: `1`
- **Values**: Not Registered (0), Registered (1)
- **Enabled**: When `DWC_EHPC_UEC_CTLOS_CBFC_SUPPORT`
- **Description**: CBFC register in/out

### Helper Macros
- `mac_uec_ctlos0_L`: `1'b0`
- `mac_uec_ctlos0_H`: `1'b1`
- `mac_uec_ctlos0_ZERO(n)`: `{(n){`mac_uec_ctlos0_L}}`
- `mac_uec_ctlos0_ONE(n)`: `({(n){`mac_uec_ctlos0_H}}>>(n-1))`
- `mac_uec_ctlos0_ALLONE(n)`: `{(n){`mac_uec_ctlos0_H}}`
- `mac_uec_ctlos0_POWER2(n)`: ``mac_uec_ctlos0_H, {(n){`mac_uec_ctlos0_L}}`
- `mac_uec_ctlos0_CDIV(m,n)`: `((m)%(n) == 0) ? (m)/(n) : (m)/(n)+1`

---

## Register Reset Values

### `DWC_EHPC_UEC_CTLOS_MINIMUM_SPACING_SEL_RST_VAL`
- **Type**: `define
- **Value**: `0`
- **Values**: `0`, `1`
- **Description**: Minimum Spacing Selection Reset Value

### `DWC_EHPC_UEC_CTLOS_TARGET_SPACING_SEL_RST_VAL`
- **Type**: `define
- **Value**: `0`
- **Values**: `0`, `1`
- **Description**: Minimum Spacing Selection Reset Value

### `DWC_EHPC_UEC_CTLOS_CF_MIN_TIMER_SEL_RST_VAL`
- **Type**: `define
- **Value**: `0`
- **Values**: `0`, `1`
- **Enabled**: When `DWC_EHPC_UEC_CTLOS_CBFC_SUPPORT`
- **Description**: CBFC CF Minimum Timer Selection Reset Value

### `DWC_EHPC_UEC_CTLOS_CF_MAX_TIMER_SEL_RST_VAL`
- **Type**: `define
- **Value**: `0`
- **Values**: `0`, `1`
- **Enabled**: When `DWC_EHPC_UEC_CTLOS_CBFC_SUPPORT`
- **Description**: CBFC CF Maximum Timer Selection Reset Value

### `DWC_EHPC_UEC_CTLOS_R_CORE_ID_RST`
- **Type**: `define
- **Value**: `32'h47353333`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Core-ID for this MAC core

### `DWC_EHPC_UEC_CTLOS_R_VER_NUMBER_RST`
- **Type**: `define
- **Value**: `32'h30313031`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Version Number of the generated package

### `DWC_EHPC_UEC_CTLOS_R_VER_TYPE_RST`
- **Type**: `define
- **Value**: `32'h6c633030`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Version Type of the generated package

### `DWC_EHPC_UEC_CTLOS_R_CORE_TS_HHMM_RST`
- **Type**: `define
- **Value**: `32'h31373537`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Timestamp when the RTL was generated in HHMM

### `DWC_EHPC_UEC_CTLOS_R_CORE_TS_MMDD_RST`
- **Type**: `define
- **Value**: `32'h31323136`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Date when the RTL was generated in MMDD

### `DWC_EHPC_UEC_CTLOS_R_CORE_TS_YYYY_RST`
- **Type**: `define
- **Value**: `32'h32303235`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Year when the RTL was generated in YYYY

---

## Package Parameters - General Options

### `PORTS`
- **Type**: parameter
- **Value**: `2`
- **Description**: Number of ports supported by the TSU instance

### `HOST_IF_REGISTER`
- **Type**: parameter
- **Value**: `1`
- **Values**: No (0), Yes (1)
- **Description**: Set to 1 to add registers to register the reg_* interface input and output pins.

### `HOST_SYS_FIRST_REG`
- **Type**: parameter
- **Value**: `8`
- **Description**: First register in system domain (defining range).

### `HOST_SYS_PORT_REG_CNT`
- **Type**: parameter
- **Value**: `24`
- **Description**: Number of registers per port page

### `HOST_SYS_LAST_REG`
- **Type**: parameter
- **Value**: `56`
- **Description**: Last register in system domain (defining range)

### `HOST_IF_AW`
- **Type**: parameter
- **Value**: `6`
- **Description**: Host interface address width

### `HOST_IF_AW_HOST`
- **Type**: parameter
- **Value**: `3`
- **Description**: Host interface address width for the host-domain registers

### `HOST_IF_AW_PORT`
- **Type**: parameter
- **Value**: `6`
- **Description**: Host interface address width for the per-port registers

### `MII_BLKS`
- **Type**: parameter
- **Value**: `5`
- **Description**: Number of MII Blocks

---
# UEC_CTRL DWC Ethernet HSE UEC Controller Defines and Parameters - Complete List

This document consolidates **ALL** defines and parameters from the uec_ctrl component files:
- `mac_uec_ctrl_DWC_ether_hse_uec_ctrl_cc_constants.svh`
- `mac_uec_ctrl_DWC_ether_hse_uec_ctrl_pkg.sv`

---

## Table of Contents
1. [Simulation Options](#simulation-options)
2. [BCM Options](#bcm-options)
3. [DFF Synchronizers](#dff-synchronizers)
4. [Clock and Reset Options](#clock-and-reset-options)
5. [UEC Controller Parameters](#uec-controller-parameters)
6. [LLR Parameters](#llr-parameters)
7. [CBFC Parameters](#cbfc-parameters)
8. [Retiming Registers](#retiming-registers)
9. [Register Reset Values](#register-reset-values)
10. [BCM Config Parameters](#bcm-config-parameters)
11. [Package Parameters - General Options](#package-parameters---general-options)
12. [Package Parameters - CBFC Parameters](#package-parameters---cbfc-parameters)
13. [Package Parameters - LLR Parameters](#package-parameters---llr-parameters)
14. [Package Parameters - Backpressure FIFO Parameters](#package-parameters---backpressure-fifo-parameters)
15. [Package Parameters - Statistics Parameters](#package-parameters---statistics-parameters)
16. [Package Parameters - Host Interface Parameters](#package-parameters---host-interface-parameters)

---

## Simulation Options

### `SNPS_ASSERT_ON`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: Always
- **Description**: Enable SVA assertions in the RTL for simulations

### `DWC_EHPC_UEC_CTRL_SVA_ENABLE`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: When `SNPS_ASSERT_ON == 1`
- **Description**: Enable MAC specific SVA assertions in the RTL for simulations

### `DWC_EHPC_SVA_ENABLE`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: When `SNPS_ASSERT_ON == 1`
- **Description**: Enable DWCLIB SVA assertions in the RTL for simulations

### `DWC_BCM_SNPS_ASSERT_ON`
- **Type**: `define
- **Value**: `(default)` = `0` (when `SNPS_ASSERT_ON == 1`)
- **Values**: `0`, `1`
- **Enabled**: When `SNPS_ASSERT_ON == 1`
- **Description**: Enable BCM SVA assertions in the RTL for simulations

### `DWC_EHPC_SVA_CONTROL`
- **Type**: `define (conditional - defined via `ifndef)
- **Value**: `1'b1`
- **Description**: Global control for dynamically controlling SVA assertions in shared code

### `DWC_EHPC_UEC_CTRL_SVA_CONTROL`
- **Type**: `define (conditional - defined via `ifndef)
- **Value**: ``mac_uec_ctrl_DWC_EHPC_SVA_CONTROL`
- **Description**: Project-specific control for dynamically controlling SVA assertions in shared code

---

## BCM Options

### `DWC_ETHER_HSE_BCM_PREFIX`
- **Type**: `define
- **Value**: `mac_uec_ctrl_DWC_ether_hse`
- **Description**: Prefix for the DWC libraries to use. Once the coreTools scripts are created this needs to be replaced by the project name, dwc_ehpc_mac16, or whatever prefix is selected. Default in RTL should be DWC_ether_hse

### `DWC_ETHER_HSE_BCM_INST_NAME(prefix,bcm)`
- **Type**: `define macro function
- **Value**: `prefix``_``bcm`
- **Description**: Macro to name the BCM instances. Necessary to have it here if the project instantiates BCM libraries directly without using the dwclib components.

---

## DFF Synchronizers

### `DWC_EHPC_UEC_CTRL_F_SYNC_TYPE__FF_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: F_SYNC_TYPE for BCM synchronizer for instances going to the target ff_clk domain. Options: 0: no synchronizer, 1: 2-stage negedge-posedge, 2: 2-stage all posedge, 3: 3-stage all posedge, 4: 4-stage all posedge

### `DWC_EHPC_UEC_CTRL_F_SYNC_TYPE__REG_CLK`
- **Type**: `define
- **Value**: `3`
- **Values**: `2`, `3`, `4`
- **Description**: F_SYNC_TYPE for BCM synchronizer for instances going to the target reg_clk domain. Options: 0: no synchronizer, 1: 2-stage negedge-posedge, 2: 2-stage all posedge, 3: 3-stage all posedge, 4: 4-stage all posedge

---

## Clock and Reset Options

### `SET_RESET_ASYNC`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Enable this option to enable asynchronous resets to all DFFs. When cleared all reset input pins are synchronous.

### `CLK_RST_F(clk, rst)`
- **Type**: `define macro function
- **Value**: `posedge clk or posedge rst`
- **Description**: Functional macro to use as sensitivity list for the processes that instantiate flip-flops. Asynchronous reset, sensibility on both clk and rst.

---

## UEC Controller Parameters

### `DWC_EHPC_UEC_CTRL_PORTS`
- **Type**: `define
- **Value**: `4`
- **Values**: `1`, `2`, `4`
- **Description**: Number of ports and segments to be supported by the UEC Controller

### `DWC_EHPC_UEC_CTRL_LLR_EN`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When selected, includes the LLR controller logic in the UEC add-on block

### `DWC_EHPC_UEC_CTRL_CBFC_EN`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: When selected, includes the CBFC controller logic in the UEC add-on block

### `DWC_EHPC_UEC_CTRL_PORT_MAX_GANGING`
- **Type**: `define
- **Value**: `2`
- **Values**: `1`, `2`, `4`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_PORTS>1`
- **Description**: When DWC_EHPC_UEC_CTRL_PORTS = {2,4}, this selects the number of segments that can be ganged up to form a higher capacity port. A value of 1 means no ganging. Each port use a single segment. A value of 2 means 2 segments can be ganged up to form a single port by port 0 and port 2 (if present). A value of 4 means that 4 segments can be ganged together by port 0, or 2 segments can be ganged together to form a single port by ports 0 and 2.

### `DWC_EHPC_UEC_CTRL_PORT2_MAX_GANGING`
- **Type**: `define
- **Value**: `2`
- **Values**: `1`, `2`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_PORTS>=2`
- **Description**: When DWC_EHPC_UEC_CTRL_PORTS = 4, this selects the number of segments that can be ganged up to form a higher capacity port by port 2. A value of 1 means no ganging by segments 2 and 3. A value of 2 means port 2 can gang segments 2 and 3.

### `DWC_EHPC_UEC_CTRL_PORT0`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 0 is present

### `DWC_EHPC_UEC_CTRL_PORT1`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 1 is present

### `DWC_EHPC_UEC_CTRL_PORT2`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 2 is present

### `DWC_EHPC_UEC_CTRL_PORT3`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 3 is present

### `DWC_EHPC_UEC_CTRL_FF_CUSTOM_PREAMBLE`
- **Type**: `define
- **Value**: `(default)` = `1` (when `DWC_EHPC_UEC_CTRL_LLR_EN==1?1:0`)
- **Values**: `0`, `1`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_LLR_EN`
- **Description**: Defines whether the signals ff<#>_stx_preamble_i and ff<#>_srx_preamble_o are present. When set to true both signals are present.

### `DWC_EHPC_UEC_CTRL_FFTX_BPF_EXT_SRAM`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Indicates if the backpressure FIFO uses an external SRAM.

### `DWC_EHPC_UEC_CTRL_TXDRAM_WIFC_REG`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Register the write interface to the TX Backpressure FIFO RAM

### `DWC_EHPC_UEC_CTRL_FFTX_SOP_SIDE`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: Selects whether the ff#_stx_sop_side_i and ff#_mtx_sop_side_o signals are present.

### `DWC_EHPC_UEC_CTRL_FFTX_EOP_SIDE`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: Selects whether the ff#_stx_eop_side_i and ff#_mtx_eop_side_o signals are present.

### `DWC_EHPC_UEC_CTRL_FFRX_SOP_SIDE`
- **Type**: `define
- **Value**: `(default)` = `1`
- **Values**: `0`, `1`
- **Description**: Selects whether the ff#_srx_sop_side_i and ff#_mrx_sop_side_o signals are present.

### `DWC_EHPC_UEC_CTRL_FFRX_EOP_SIDE`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Selects whether the ff#_srx_eop_side_i and ff#_mrx_eop_side_o signals are present.

### `DWC_EHPC_UEC_CTRL_DECL_MODE_SEL`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Determines whether the signal c_mode_sel_i is present based on port ganging

---

## LLR Parameters

### `DWC_EHPC_UEC_CTRL_LLR_PORT0`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 0 LLR is present

### `DWC_EHPC_UEC_CTRL_LLR_PORT1`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 1 LLR is present

### `DWC_EHPC_UEC_CTRL_LLR_PORT2`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 2 LLR is present

### `DWC_EHPC_UEC_CTRL_LLR_PORT3`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 3 LLR is present

### `DWC_EHPC_UEC_CTRL_LLR_PORTS_EQ1`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: Port Number is 1

### `DWC_EHPC_UEC_CTRL_LLR_PORTS_EQ2`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: Port Number is 2

### `DWC_EHPC_UEC_CTRL_LLR_PORTS_LG2`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port Number is larger or equal than 2

### `DWC_EHPC_UEC_CTRL_LLR_PORTS_EQ4`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port Number is 4

### `DWC_EHPC_UEC_CTRL_LLR_PORT_MAX_GANGING_LG2`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Max ganging Port Number of Port0 is larger or equal than 2

### `DWC_EHPC_UEC_CTRL_LLR_PORT_MAX_GANGING_EQ2`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Max ganging Port Number of Port2 is equal to 2

### `DWC_EHPC_UEC_CTRL_LLR_PORT_MAX_GANGING_EQ4`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Description**: Max ganging Port Number of Port0 is equal to 4

### `DWC_EHPC_UEC_CTRL_LLR_PORT0_GANGING_SUPT`
- **Type**: `define
- **Value**: `defined`
- **Description**: Port 0 Ganging Support

### `DWC_EHPC_UEC_CTRL_LLR_PORT1_GANGING_SUPT`
- **Type**: `define
- **Value**: `defined`
- **Description**: Port 1 Ganging Support

### `DWC_EHPC_UEC_CTRL_LLR_PORT2_GANGING_SUPT`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port2 Ganging Support

### `DWC_EHPC_UEC_CTRL_LLR_PORT3_GANGING_SUPT`
- **Type**: `define
- **Value**: `defined`
- **Description**: Port 3 Ganging Support

### Helper Macros
- `mac_uec_ctrl_L`: `1'b0`
- `mac_uec_ctrl_H`: `1'b1`
- `mac_uec_ctrl_ZERO(n)`: `{(n){`mac_uec_ctrl_L}}`
- `mac_uec_ctrl_ONE(n)`: `({(n){`mac_uec_ctrl_H}}>>(n-1))`
- `mac_uec_ctrl_ALLONE(n)`: `{(n){`mac_uec_ctrl_H}}`
- `mac_uec_ctrl_POWER2(n)`: ``mac_uec_ctrl_H, {(n){`mac_uec_ctrl_L}}`
- `mac_uec_ctrl_CDIV(m,n)`: `((m)%(n) == 0) ? (m)/(n) : (m)/(n)+1`

---

## CBFC Parameters

### `DWC_EHPC_UEC_CTRL_CBFC_PORT0`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 0 CBFC is present

### `DWC_EHPC_UEC_CTRL_CBFC_PORT1`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 1 CBFC is present

### `DWC_EHPC_UEC_CTRL_CBFC_PORT2`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 2 CBFC is present

### `DWC_EHPC_UEC_CTRL_CBFC_PORT3`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Port 3 CBFC is present

---

## Retiming Registers

### `DWC_EHPC_UEC_CTRL_CBFC_TX_OR`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Description**: Instantiate output registers at the CBFC Tx interface. Normally needed only when LLR is also present

---

## Register Reset Values

### `DWC_EHPC_UEC_CTRL_R_CORE_ID_RST`
- **Type**: `define
- **Value**: `32'h47353333`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Core-ID for this MAC core

### `DWC_EHPC_UEC_CTRL_R_VER_NUMBER_RST`
- **Type**: `define
- **Value**: `32'h30313030`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Version Number of the generated package

### `DWC_EHPC_UEC_CTRL_R_VER_TYPE_RST`
- **Type**: `define
- **Value**: `32'h65613030`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Version Type of the generated package

### `DWC_EHPC_UEC_CTRL_R_CORE_TS_HHMM_RST`
- **Type**: `define
- **Value**: `32'h31373537`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Timestamp when the RTL was generated in HHMM

### `DWC_EHPC_UEC_CTRL_R_CORE_TS_MMDD_RST`
- **Type**: `define
- **Value**: `32'h31323136`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Date when the RTL was generated in MMDD

### `DWC_EHPC_UEC_CTRL_R_CORE_TS_YYYY_RST`
- **Type**: `define
- **Value**: `32'h32303235`
- **Values**: `0x0`, ..., `0xffffffff`
- **Description**: Year when the RTL was generated in YYYY

---

## BCM Config Parameters

### `RM_BCM00_NAND`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm00_nand.sv will be enable/present in the design.

### `RM_BCM00_AND`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm00_and.sv will be enable/present in the design.

### `RM_BCM00_OR`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm00_or.sv will be enable/present in the design.

### `RM_BCM00_CK_INV`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm00_ck_inv.sv will be enable/present in the design.

### `RM_BCM00_MAJ`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm00_maj.sv will be enable/present in the design.

### `RM_BCM02`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm02.sv will be enable/present in the design.

### `RM_BCM02_CDC`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm02_cdc.sv will be enable/present in the design.

### `RM_BCM03`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm03.sv will be enable/present in the design.

### `RM_BCM05`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm05.sv will be enable/present in the design.

### `RM_BCM06`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm06.sv will be enable/present in the design.

### `RM_BCM07`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm07.sv will be enable/present in the design.

### `RM_BCM21`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm21.sv will be enable/present in the design.

### `RM_BCM22`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm22.sv will be enable/present in the design.

### `RM_BCM23`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm23.sv will be enable/present in the design.

### `RM_BCM25`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm25.sv will be enable/present in the design.

### `RM_BCM26`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm26.sv will be enable/present in the design.

### `RM_BCM57`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm57.sv will be enable/present in the design.

### `RM_BCM58`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm58.sv will be enable/present in the design.

### `RM_BCM58_ATV`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm58_atv.sv will be enable/present in the design.

### `RM_BCM95`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bcm95.sv will be enable/present in the design.

### `RM_BVM02`
- **Type**: `define
- **Value**: `(default)` = `0`
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_bvm02.sv will be enable/present in the design.

### `RM_SVA01`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva01.sv will be enable/present in the design.

### `RM_SVA02`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva02.sv will be enable/present in the design.

### `RM_SVA03`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva03.sv will be enable/present in the design.

### `RM_SVA04`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva04.sv will be enable/present in the design.

### `RM_SVA05`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva05.sv will be enable/present in the design.

### `RM_SVA06`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva06.sv will be enable/present in the design.

### `RM_SVA07`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva07.sv will be enable/present in the design.

### `RM_SVA08`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva08.sv will be enable/present in the design.

### `RM_SVA12_B`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva12_b.sv will be enable/present in the design.

### `RM_SVA12_C`
- **Type**: `define
- **Value**: `defined` (default: `1`)
- **Values**: `0`, `1`
- **Enabled**: `0` (disabled)
- **Description**: If set disable, DWC_ether_hse_sva12_c.sv will be enable/present in the design.

---

## Package Parameters - General Options

### `PORTS`
- **Type**: parameter
- **Value**: `4`
- **Description**: Number of ports supported by the UEC instance

### `PORTS_BITS`
- **Type**: parameter
- **Value**: `2`
- **Description**: Number of bits to index PORTS

### `PORT_SEG_GANG`
- **Type**: parameter
- **Value**: `2`
- **Values**: `1`, `2`, `4`
- **Description**: When DWC_EHPC_UEC_CTRL_PORTS = {2,4}, this selects the number of segments that can be ganged up to form a higher capacity port. A value of 2 means 2 segments can be ganged up to form a single port. A value of 4 means that 4 segments can be ganged together to form a single port, or 2 segments can be ganged together to form a single port.

### `FFTX_SOP_SIDE_WIDTH`
- **Type**: parameter
- **Value**: `0`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_FFTX_SOP_SIDE`
- **Description**: Width of the sideband information for transmitted frames to MAC, which is valid with the start of packet.

### `FFTX_EOP_SIDE_WIDTH`
- **Type**: parameter
- **Value**: `0`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_FFTX_EOP_SIDE`
- **Description**: Width of the sideband information for transmitted frames to MAC, which is valid with the end of packet.

### `FFRX_SOP_SIDE_WIDTH`
- **Type**: parameter
- **Value**: `0`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_FFRX_SOP_SIDE`
- **Description**: Width of the sideband information of received frames from MAC, which is valid with the start of packet.

### `FFRX_EOP_SIDE_WIDTH`
- **Type**: parameter
- **Value**: `8`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_FFRX_EOP_SIDE`
- **Description**: Width of the sideband information of received frames from MAC, which is valid with the end of packet.

### `MODE_SEL_WIDTH`
- **Type**: parameter
- **Value**: `2`
- **Description**: Number of bits for the input signal c_mode_sel_i. The width depends on whether port ganging is supported for 800Gbit/s and 1600Gbit/s. See databook for more details.

---

## Package Parameters - CBFC Parameters

### `CBFC_NUMVC`
- **Type**: parameter
- **Value**: `4`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_CBFC_EN`
- **Description**: Number of VC supported by the CBFC controller per port

### `CBFC_NUMVC_BITS`
- **Type**: parameter
- **Value**: `2`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_CBFC_EN`
- **Description**: Number of bits to represent CBFC_NUMVC

### `CBFC_MAX_INFLIGHT_VC_RETURN`
- **Type**: parameter
- **Value**: `64`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_CBFC_EN`
- **Description**: Maximum number of received in-flight packets waiting for a VC index return from the application logic. This number is per segment. The value must be large enough to account for the maximum latency when returning the frame's VC including any pipeline registers between the CBFC controller and application logic.

### `CBFC_PKTID_BITS`
- **Type**: parameter
- **Value**: `7`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_CBFC_EN`
- **Description**: Number of bits to use for the ff_srx_pktid_o[] output signal.

### `CBFC_AVAIL_8BYTES_BITS`
- **Type**: parameter
- **Value**: `14`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_CBFC_EN`
- **Description**: Number of bits to use for the CBFC p<#>_cbfc_tx_vc_avail_8bytes_o output signal. The maximum possible value is log2(MAX(CREDITSIZE))+(20-3) = 31-bits based on the maximum credit size of 2048 bytes, 20 bits used for the credit counters, and 3 bits for the 8 bytes units and the size of the credit used counters. The default value allows up to 16KBytes of bytes to be indicated, saturating at 16KBytes.

### `CBFC_RX_CF_VALUE_BITS`
- **Type**: parameter
- **Value**: `9`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_CBFC_EN`
- **Description**: Number of bits to use for the credit-free value signal ps<#>_cbfc_rx_cf_value_i. The width must be set to log2((MAX_FRM_LENGTH+PKTOVHD) / min(CREDITSIZE)). For frames of 9000 bytes and CREDITSIZE of 32 bytes 9 bits are needed

---

## Package Parameters - LLR Parameters

### `LLR_DATABUF_DEPTH`
- **Type**: parameter
- **Value**: `1024`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_LLR_EN`
- **Description**: Selects the total depth of the LLR replay buffer in units of 64 Byte cells per SRAM instance. There is one instance per segment. When 2 or 4 segments are ganged-up, then the available depth for the data replay buffer capacity is multiplied by that factor. See section 2.2.3.1 for details. The width of this buffer memory is 512b (64B).

### `LLR_DATABUF_ADDR_BITS`
- **Type**: parameter
- **Value**: `10`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_LLR_EN`
- **Description**: Number of bits to represent LLR_DATABUF_DEPTH-1.

### `LLR_DATABUF_READ_LATENCY`
- **Type**: parameter
- **Value**: `2`
- **Values**: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_LLR_EN`
- **Description**: Indicates the read latency of the data buffer SRAM.

### `LLR_DATABUF_WRITE_LATENCY`
- **Type**: parameter
- **Value**: `2`
- **Values**: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_LLR_EN`
- **Description**: Indicates the write latency of the data buffer SRAM.

### `LLR_DATABUF_AVAIL_MAX_BITS`
- **Type**: parameter
- **Value**: `12`
- **Description**: Maximum number of bits for the output pin p<#>_llr_replay_bufavail_o. Used internally

### `LLR_DATABUF_AVAIL_P0_BITS`
- **Type**: parameter
- **Value**: `12`
- **Description**: Number of bits for the output pin p0_llr_replay_bufavail_o

### `LLR_DATABUF_AVAIL_P1_BITS`
- **Type**: parameter
- **Value**: `10`
- **Description**: Number of bits for the output pin p1_llr_replay_bufavail_o

### `LLR_DATABUF_AVAIL_P2_BITS`
- **Type**: parameter
- **Value**: `11`
- **Description**: Number of bits for the output pin p2_llr_replay_bufavail_o

### `LLR_DATABUF_AVAIL_P3_BITS`
- **Type**: parameter
- **Value**: `10`
- **Description**: Number of bits for the output pin p3_llr_replay_bufavail_o

### `LLR_PKTBUF_DEPTH`
- **Type**: parameter
- **Value**: `1024`
- **Description**: Selects the total capacity of the LLR replay buffer in terms of maximum number of packets that can be stored, per SRAM instance. There is one instance per segment. When 2 or 4 segments are ganged-up, then the packet replay buffer capacity is multiplied by that factor. See section 2.2.3.2 for details.

### `LLR_PKTBUF_ADDR_BITS`
- **Type**: parameter
- **Value**: `10`
- **Description**: Number of bits to represent LLR_PKTBUF_DEPTH-1.

### `LLR_PKTBUF_WIDTH`
- **Type**: parameter
- **Value**: `22`
- **Description**: Defines the width of the LLR packet buffer memory.

### `LLR_PKTBUF_READ_LATENCY`
- **Type**: parameter
- **Value**: `2`
- **Values**: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_LLR_EN`
- **Description**: Indicates the read latency of the packet buffer SRAM.

### `LLR_PKTBUF_WRITE_LATENCY`
- **Type**: parameter
- **Value**: `2`
- **Values**: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`
- **Enabled**: When `DWC_EHPC_UEC_CTRL_LLR_EN`
- **Description**: Indicates the write latency of the packet buffer SRAM.

### `LLR_PKTBUF_AVAIL_MAX_BITS`
- **Type**: parameter
- **Value**: `12`
- **Description**: Maximum number of bits for the output pin p<#>_llr_replay_pktavail_o. Used internally

### `LLR_PKTBUF_AVAIL_P0_BITS`
- **Type**: parameter
- **Value**: `12`
- **Description**: Number of bits for the output pin p0_llr_replay_pktavail_o

### `LLR_PKTBUF_AVAIL_P1_BITS`
- **Type**: parameter
- **Value**: `10`
- **Description**: Number of bits for the output pin p1_llr_replay_pktavail_o

### `LLR_PKTBUF_AVAIL_P2_BITS`
- **Type**: parameter
- **Value**: `11`
- **Description**: Number of bits for the output pin p2_llr_replay_pktavail_o

### `LLR_PKTBUF_AVAIL_P3_BITS`
- **Type**: parameter
- **Value**: `10`
- **Description**: Number of bits for the output pin p3_llr_replay_pktavail_o

---

## Package Parameters - Backpressure FIFO Parameters

### `FFTX_BPF_DEPTH`
- **Type**: parameter
- **Value**: `64`
- **Description**: Depth of the backpressure FIFO in the ff_tx interface. The depth must match the round-trip latency from ff_tx_rdy -> ff_tx_wren plus I/O registers and internal delays of the controller.

### `FFTX_BPF_WIDTH`
- **Type**: parameter
- **Value**: `524`
- **Description**: Width of the backpressure FIFO in the ff_tx interface.

### `FFTX_BPF_ADDR_BITS`
- **Type**: parameter
- **Value**: `6`
- **Description**: Number of bits to represent FFTX_BPF_DEPTH-1.

### `FFTX_BPF_READ_LATENCY`
- **Type**: parameter
- **Value**: `2`
- **Description**: Indicates the read latency of the backpressure FIFO SRAM. Only relevant if FFTX_BPF_EXT_SRAM is set to true.

---

## Package Parameters - Statistics Parameters

### `STATS_PAGE_SIZE`
- **Type**: parameter
- **Value**: `40`
- **Description**: Number of memory entries for the statistic counters banks, per port. Default: If DWC_EHPC_UEC_CTRL_LLR_EN && DWC_EHPC_UEC_CTRL_CBFC_EN: STATS_PAGE_SIZE = 40. Else If DWC_EHPC_UEC_CTRL_LLR_EN: STATS_PAGE_SIZE = 32. Else: STATS_PAGE_SIZE = 8. Refer to section 4.5.2 for details.

### `STATS_MEM_DEPTH`
- **Type**: parameter
- **Value**: `160`
- **Description**: Number of memory entries for the statistic counters banks, total.

### `STATS_PAGE_ADDR_BITS`
- **Type**: parameter
- **Value**: `6`
- **Description**: Bits to address STATS_PAGE_SIZE.

### `STATS_MEM_ADDR_BITS`
- **Type**: parameter
- **Value**: `8`
- **Description**: Bits to address STATS_MEM_DEPTH

### `STATS_SRAM_READ_LATENCY`
- **Type**: parameter
- **Value**: `2`
- **Values**: `1`, `2`
- **Description**: Defines the read-latency of the SRAMs used for statistics.

### `STATS_SATURATE`
- **Type**: parameter
- **Value**: `1`
- **Description**: When enabled the Statistics counters support a saturation option. This requires additional logic. The saturation option can be enabled and disabled via a configuration register

### `STATS_PCNT`
- **Type**: parameter
- **Value**: `39`
- **Description**: Total number of counters instantiated in the statistics block.

### `STATS_PWIDTH`
- **Type**: parameter
- **Value**: `8`
- **Description**: Width of the prescaler for the statistics. TODO: Determine the default values for various number of ports

### `STATS_PCNT_SZ`
- **Type**: parameter
- **Value**: `78'h2954016801941659556`
- **Description**: Size of the counters. This is a vector with 2 bits per counter to set its size: 2'b 00: 16-bit(MEMWIDTH/2); 2'b 01: 32-bit (MEMWIDTH); 2'b 1x: 64-bit (MEMWIDTH*2)

---

## Package Parameters - Host Interface Parameters

### `HOST_IF_REGISTER`
- **Type**: parameter
- **Value**: `1`
- **Values**: No (0), Yes (1)
- **Description**: Set to 1 to add registers to register the reg_* interface input and output pins.

### `HOST_SYS_FIRST_REG`
- **Type**: parameter
- **Value**: `8`
- **Description**: First register in system domain (defining range).

### `HOST_SYS_FIRST_GLB_REG`
- **Type**: parameter
- **Value**: `8`
- **Description**: Host interface global address for first GLOBAL register (absolute)

### `HOST_SYS_LAST_GLB_REG`
- **Type**: parameter
- **Value**: `11`
- **Description**: Host interface global address for last GLOBAL register (absolute)

### `HOST_SYS_PORT_CTRL_REG_CNT`
- **Type**: parameter
- **Value**: `4`
- **Description**: Number of registers per port page. Block 0: common registers

### `HOST_SYS_PORT_LLR_REG_CNT`
- **Type**: parameter
- **Value**: `24`
- **Description**: Number of registers per port page. Block 1: LLR registers

### `HOST_SYS_PORT_CBFC_REG_CNT`
- **Type**: parameter
- **Value**: `36`
- **Description**: Number of registers per port page. Block 2: CBFC registers

### `HOST_SYS_PORT_REG_CNT`
- **Type**: parameter
- **Value**: `64`
- **Description**: Number of base registers per port page. Sum of all per-port registers

### `HOST_SYS_STAT_REG_CNT`
- **Type**: parameter
- **Value**: `220`
- **Description**: Number of registers for the statistic counters

### `HOST_SYS_STAT_CNT_OFFSET`
- **Type**: parameter
- **Value**: `2048`
- **Description**: Start offset for the statistics

### `HOST_SYS_LAST_REG`
- **Type**: parameter
- **Value**: `731`
- **Description**: Last register in system domain (defining range)

### `HOST_IF_AW`
- **Type**: parameter
- **Value**: `10`
- **Description**: Host interface address width

### `HOST_IF_AW_HOST`
- **Type**: parameter
- **Value**: `3`
- **Description**: Host interface address width for the host-domain registers

### `HOST_IF_AW_PORT`
- **Type**: parameter
- **Value**: `8`
- **Description**: Host interface address width for the per-port registers

### `HOST_IF_STAT_AW`
- **Type**: parameter
- **Value**: `8`
- **Description**: Width for the address of the statistic counters

---
