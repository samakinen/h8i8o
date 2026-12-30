# KNX Data Secure on the H8i8o

The `standard` variant is a KNX Data Secure device. The `extended` variant is a plain one.
How KNstaX implements Data Secure, and what it keeps in flash, is in its
[Data Secure reference](../external/KNstaX/docs/reference/data_secure.md). This document covers
the board: what is in the firmware, how to commission it, and its limits.

## What the firmware does

- **Security Interface Object** with fixed tables (`knx.defconfig`): 64 group keys (one per
  group address the address table can hold), 16 senders in the Security Individual Address
  Table and 16 more slots for senders' sequence numbers, 2 point-to-point keys. The product
  file declares the same sizes; ETS cannot download more than the device holds. Nothing in a
  secure download allocates, so it works with the heap locked.
- **Factory Tool Key (FDSK)**, made from the random source at the first start and kept in the
  flash log among the firmware's own records (0x7F01). Neither a factory reset (Master Reset
  02h) nor a firmware update with a new persistence layout erases it; only a full erase of the
  flash does, which makes a new key and a new device certificate.
- **Device certificate**: the RTT log prints it at every start, with the Data Secure state,
  and the command `k` on request; `tools/scripts/flash.sh` reads it after programming and saves
  it. It is the serial number and the FDSK in the form ETS asks for (36 characters, six groups
  of six).
- **Random source** (the S-A_Sync random and the FDSK): AES-128 in counter mode, keyed at
  every start from 1024 conversions of the temperature sensor and V<sub>REFINT</sub> (their low
  bits are noise), the MCU's unique ID, the time and a start counter kept in flash (0x7F02),
  which makes every seeding different whatever the noise (KNstaX's
  `knx::security::SeededRandom`).
- **Sequence numbers**: the sending number is reserved ahead in flash, and the partners' last
  valid numbers are saved at least every 15 minutes and when the bus power fails: at the
  `SAVE` edge (`requestPowerFailSave()`), and again by KNstaX itself once the loss is
  debounced.
- **Security Mode** belongs to ETS: the device starts with it off and plain commissioning
  still works; ETS switches it on at the end of a secure download.
- **Services ETS uses with a secure device**, which KNstaX switches on with Data Secure: the
  extended memory services (the product file declares them, so ETS writes the parameters and
  tables with `A_MemoryExtended_Write`) and the group object diagnostics (see below).

## Commissioning with ETS6

1. Build and import the product file
   ([ets-product.md](ets-product.md)).
2. Note the device certificate. `tools/scripts/flash.sh` prints it after programming and saves
   it as `h8i8o-<serial>.cert.txt`; write it on a label on the device, where a commercial
   device has its certificate printed. Later the RTT log shows it at every start (the line
   `device certificate XXXXXX-XXXXXX-XXXXXX-XXXXXX-XXXXXX-XXXXXX`), and the command `k` prints
   it on request. The next line says `tool key FDSK` until ETS has commissioned the device.
3. In ETS6, add the device to a project that has a project password, and enter the device
   certificate for it (ETS asks for it when the device is added, or later in the device's
   properties).
4. Set the security of the group addresses (or objects) that should be secured.
5. Program the individual address and download the application as usual. ETS talks to the
   device with the FDSK, installs a tool key of its own and the keys of the secured group
   addresses, and switches Security Mode on. After that `k` shows `data secure on, tool key
   from ETS`.

To switch a secured group address from the Group Monitor through an interface that cannot
secure telegrams itself (a plain KNXnet/IP interface), ETS6 asks the device to send the
telegram on its behalf with the group object diagnostics. The monitor then shows the device's
individual address as the sender of the write.

A factory reset (the button, 10 s) returns the device to the FDSK with Security Mode off, so
ETS can commission it again with the same certificate.

Keep the device certificate with the device, and out of version control (the repository
ignores `h8i8o-*.cert.txt`): it is the key to the device until ETS has installed its own, and
again after a factory reset.

## What has been checked

On the board with ETS6: secure commissioning with the device certificate, with the address
assigned by programming button and by serial number; full and partial secured downloads; secured
group communication in both directions, including the central switch; and a bus power cut, after
which communication and downloads carried on with the keys and sequence numbers the device had
stored. Plain group writes to secured addresses, plain reads and plain management access are
refused. With BusForge: the log of refused telegrams, which survives a restart, and a factory
reset out of a secured state, which keeps the device certificate.

## What Data Secure protects

Data Secure protects the bus: telegrams are authenticated, and encrypted where ETS sets it, so
a device on the bus without the keys can neither read them nor send ones the others accept.
It does not protect a device in someone's hands. Whoever can open the H8i8o can switch its
outputs directly and reprogram it over the debug pads, so the firmware does not set the flash
read protection: it would add nothing against that, and it would end the RTT diagnostics and
reprogramming without a full erase.

The keys are therefore readable from the flash by anyone with a probe. For the device's own
keys (the FDSK and the tool key from ETS) that gives nothing beyond what physical access
already gives. The group keys are different: a group key belongs to a group address, and every
device on that address holds it. Someone who reads them from one H8i8o can, with access to the
bus anywhere, read and send secured telegrams on those addresses for the other devices too. It
matters where the H8i8o shares a secured group address with something sensitive and is easier
to reach than the bus itself.

## Memory

The `standard` image, Data Secure included, takes 114,380 B of the 120 KiB image region. A
secured telegram puts about 1.6 KiB of buffers on the stack in and around the CCM, which is why
the stack reserve is 5 KiB; the highest peak seen on the board is 3,576 B. The key tables are in
static storage. [firmware.md](firmware.md#memory) has the whole account.

## Limits

- **The noise source** is the ADC's conversion noise at the shortest sampling time. Its
  entropy has not been measured on the board; the start counter keeps the S-A_Sync random
  from repeating either way, but the FDSK's unpredictability rests on the noise.
- **A sender outside the Security Individual Address Table** takes one of 16 slots; when they
  are full its secured telegrams are refused, with `InvalidSender` in the log. ETS lists the
  partners of a project in the table.
