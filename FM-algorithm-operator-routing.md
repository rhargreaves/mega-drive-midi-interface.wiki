Output operators are coloured blue. Operator 1 can also feedback into itself (see CC 15). Operators are numbered in the same order as the register placement (e.g. 0x30, 0x34, 0x38, 0x3C).

| Algorithm | Operator Arrangement                |
| --------- | ----------------------------------- |
| 0         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/0.svg?sanitize=true" /> |
| 1         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/1.svg?sanitize=true" /> |
| 2         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/2.svg?sanitize=true" /> |
| 3         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/3.svg?sanitize=true" /> |
| 4         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/4.svg?sanitize=true" /> |
| 5         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/5.svg?sanitize=true" /> |
| 6         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/6.svg?sanitize=true" /> |
| 7         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/7.svg?sanitize=true" /> |

_Note: Documentation on the YM2612 frequently muddles the second and third operators of algorithms 0 to 4 and 6. This is likely due to the original SEGA documentation incorrectly labelling the operator register addresses in sequential order, rather than 1st, 3rd, 2nd, 4th. That said, it seems to be generally common to keep the sequential order of the register addresses and simply correct the layout diagrams. This project favours this approach._