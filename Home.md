# caress_bela Wiki
## Hardware Notes
### Power
The Bela is powered through the MO board, the current is sent through a relay that opens/closes based on the power switch.

A shutdown signal is sent to the Bela before power is cut to ensure a safe shutdown. 

The __sig__ pin on the MO should be sent to P9_27 on the Bela.

The details of how shutdown on a Bela can be controlled can be further read here: https://github.com/BelaPlatform/Bela/wiki/Powering-off-the-board