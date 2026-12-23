# Electric Guitar Output Jack Repair and Mechanical Reinforcement

**Project 01 | Electronics Repair Portfolio**  
**Technician:** Bobo Nikolov  
**Device:** Electric guitar  
**Date documented:** 23 December 2026  
**Status:** Functional repair completed; multimeter verification pending

## 1. Project overview

This project documents the repair of an electric guitar's 6.35 mm output jack and a modification to its wire routing intended to improve mechanical reliability. The original fault was a disconnected red conductor, while the white conductor remained attached to its terminal.

The repair included desoldering, terminal preparation, cutting and stripping the existing conductors, pre-tinning, resoldering, improving cable placement, and verifying the repaired guitar through an amplifier.

Rather than only restoring the disconnected connection, I investigated the likely mechanical cause and modified both wire terminations to reduce the risk of the same fault recurring.

## 2. Original fault and root-cause analysis

The red wire had originally detached from one of the output jack terminals. On inspection, I found that the original wiring was routed from the inside of the terminal lugs towards the outside, close to the inserted plug and the jack's moving contact spring.

The limited clearance created a potential interference point. Repeated plug insertion and removal could mechanically stress the wire or its solder joint, eventually contributing to disconnection. This was the suspected failure mechanism based on the original arrangement and the physical inspection; it has not been conclusively established by a long-term mechanical test.

The original electrical configuration was retained. The change was made to the physical routing of the conductors, not to the underlying guitar circuit.

> **Documentation note:** The initial repair took place before this photographic record was created. To document the process, I reconstructed the original condition with the red wire disconnected and the white wire attached, then performed and documented the rework again. The photographs of the disconnected wire are therefore a reconstruction of the original fault, not photographs taken at the moment of failure.

### Reconstructed fault

| Disconnected red wire | Alternate view of the jack |
|:---:|:---:|
| <img src="photos/IMG_5522.jpeg" alt="Reconstructed red wire disconnection" width="320"> | <img src="photos/IMG_5523.jpeg" alt="Alternative close-up of reconstructed disconnected conductor" width="320"> |

*Figures 1–2. Reconstructed failure condition, showing the red conductor disconnected and the white conductor still attached to its original terminal.*

### Mechanical clearance analysis

<img src="photos/IMG_5524.jpeg" alt="Output jack with an inserted plug showing limited clearance around the original white wire" width="420">

*Figure 3. Fully inserted instrument plug, showing the relative positions of the original wire routing, solder lugs and contact spring.*

## 3. Equipment and materials

- Hakko FX-888DX temperature-controlled soldering station
- Solder wire and flux
- Copper desoldering braid
- Wire cutter and stripper
- Helping-hands work holder
- Silicone work mat
- Instrument cable and guitar amplifier for functional testing

A UNI-T digital multimeter has been ordered but was not available at the time of this repair. No electrical measurement values are claimed in this report.

## 4. Repair methodology

### 4.1 Disassembly and inspection

I accessed the guitar's electronics cavity, removed the output jack from its mounting position and inspected the original terminations. The guitar was disconnected from the amplifier during the soldering work.

Both original wire positions were recorded so that their electrical connections could be preserved during reassembly.

### 4.2 Desoldering and terminal preparation

Both conductors were removed from the jack. I used copper desoldering braid to remove old solder from the termination points and attempted to clean the existing residue around the assembly.

Some amber-brown material remained around the insulating base. Its composition was not confirmed; the material was not forcibly removed to avoid damaging the insulation or jack structure.

<img src="photos/IMG_5526.jpeg" alt="Output jack after desoldering both conductors, with copper braid visible" width="420">

*Figure 4. Both wires disconnected and existing solder removed using copper desoldering braid.*

### 4.3 Wire preparation

The old termination was trimmed, the insulation stripped and fresh exposed conductor pre-tinned before soldering. This prepared the wire for reconnection without relying on the previously used termination.

<img src="photos/IMG_5527.jpeg" alt="White wire after trimming, stripping and tinning" width="420">

*Figure 5. White conductor held in the helping-hands tool after cutting, stripping and pre-tinning.*

### 4.4 White conductor reinstallation

The white wire was reconnected to its original terminal, with the wire positioned externally rather than along the plug's central insertion path. I inspected the connection with an instrument plug fully inserted to evaluate clearance.

| Resoldered white conductor | Clearance inspection |
|:---:|:---:|
| <img src="photos/IMG_5528.jpeg" alt="Resoldered white conductor with externally positioned wire" width="320"> | <img src="photos/IMG_5529.jpeg" alt="White conductor and fully inserted plug viewed from another angle" width="320"> |

*Figures 6–7. White conductor reconnected with revised routing and inspected against the fully inserted plug.*

### 4.5 Red conductor reinstallation and final routing

I reconnected the red conductor to its original terminal using the same routing principle. Both connections were positioned away from the central plug and moving contact area, while retaining the original electrical configuration.

The completed wire arrangement was less congested than the previous arrangement.

<img src="photos/IMG_5530.jpeg" alt="Completed output jack with both red and white wires routed outside the plug path" width="420">

*Figure 8. Completed output jack rework showing both wires soldered to their original terminals and routed externally, with the instrument plug fully inserted.*

## 5. Verification and results

After reassembly, I connected the guitar to an amplifier and confirmed that the instrument operated successfully.

| Verification | Result | Method |
|---|---|---|
| Red conductor reconnected | Completed | Visual inspection |
| White conductor reconnected | Completed | Visual inspection |
| Improved wire routing | Completed | Visual inspection |
| Clearance with plug fully inserted | No obvious interference observed | Mechanical inspection |
| Internal cable organisation | Improved | Comparison with previous arrangement |
| Guitar audio output | Passed | Functional amplifier test |
| Terminal continuity | Pending | Digital multimeter |
| Ground-path verification | Pending | Digital multimeter |
| Unintended short-circuit inspection | Pending | Digital multimeter |
| Long-term mechanical durability | Not yet established | Extended use |

The successful amplifier test establishes functional audio output following the repair. It does not replace quantitative continuity or resistance testing and does not guarantee long-term durability.

## 6. Pending electrical verification

Once the multimeter arrives, I will document the jack's terminal identification, continuity of the repaired conductors, ground connection and any unintended short circuit between the signal and ground paths. Measurements will be interpreted in the context of the guitar's pickup and control circuitry.

A separate measurements record will be added to this project after testing. No readings have been invented or estimated.

## 7. Conclusion

The output jack was successfully reworked and the guitar's audio output restored. In addition to reconnecting the detached conductor, the project addressed a suspected mechanical cause by repositioning both conductors outside the plug insertion path.

The revised assembly offers visibly improved wire placement and reduces the potential for interference with the inserted plug. The successful functional test confirmed that the guitar operates after the repair. Electrical measurement and long-term reliability testing remain outstanding.

## Skills demonstrated

- Fault inspection and root-cause analysis
- Desoldering with copper braid
- Through-hole solder lug rework
- Wire cutting, stripping and pre-tinning
- Mechanical clearance inspection
- Cable organisation and preventive repair
- Functional testing and technical documentation
