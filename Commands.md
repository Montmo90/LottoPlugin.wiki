# Help
| Command: | Help |
| - | :- |
| Command: | `!lotto help` |
| Description: | Open a window and displays all the commands (players don't see admin commands) |

# Players
| Command: | Information |
| - | :- |
| Command: | `!lotto info` |
| Description: | Open a window and displays the Lotto informations |
* The Lotto is open or closed
* The next draw
* If you played
* The price of the ticket
* You can play multiple times
* The interval of the number that can be played
* The jackpot
* The gains recove
* The number of draws and the number of winners

| Command: | Play |
| - | :- |
| Command: | `!lotto play <number>` |
| Description: | Allows you to play lotto, replace ``<number>`` with the number you want to play |

| Command: | Recove |
| - | :- |
| Command: | `!lotto recove` |
| Description: | Allows you to recover your gain |

# Admins
## Settings:
| Command: | Configuration |
| - | :- |
| Command: | `!lotto config` |
| Description: | Open a window and displays the Lotto configurations |
* The Lotto is open or closed
* The price of the ticket
* You can play multiple times
* The jackpot
* The gain added after each lotto draw
* The maximum amout of the jackpot
* The gain is added to the jackpot as long as the lotto is not won
* The jackpot is shared between the winners
* The automatic draw
* The day draw
* The hour draw
* The next draw

| Command: | Open |
| - | :- |
| Command: | `!lotto open <bool>` |
| Description: | Open or close the Lotto, replace ``<bool>`` with ``true`` to open and ``flase`` to close |

| Command: | Max number |
| - | :- |
| Command: | `!lotto number max <number>` |
| Description: | Changes the maximum number of the interval that can be played, replace ``<number>`` with a number |

## Ticket:
| Command: | Price |
| - | :- |
| Command: | `!lotto ticket prix <number>` |
| Description: | Change the ticket price, replace ``<number>`` with a new price |

| Command: | Multiple |
| - | :- |
| Command: | `!lotto ticket multiple <bool>` |
| Description: | Players can play Lotto multiple times, replace ``<bool>`` with ``true`` or ``false`` |

## Gain:
| Command: | Gain |
| - | :- |
| Command: | `!lotto gain <number>` |
| Description: | Add this gain to the jackpot after each lotto draw whether it is won or lost, replace ``<number>`` with a number|

| Command: | Max |
| - | :- |
| Command: | `!lotto gain max <number>` |
| Description: | Modifies the maximum jackpot that can be won, replace ``<number>`` with a number |

| Command: | Cumulate |
| - | :- |
| Command: | `!lotto gain cumulate <bool>` |
| Description: | Adds the gain to the jackpot after each draw, replace ``<bool>`` with ``true`` or ``false`` |

| Command: | Add |
| - | :- |
| Command: | `!lotto gain add <number>` |
| Description: | Adds the amount to the jackpot, replace ``<number>`` with a number |

| Command: | Remove |
| - | :- |
| Command: | `!lotto gain remove <number>` |
| Description: | Remove the amount to the jackpot, replace ``<number>`` with a number |

| Command: | Partage |
| - | :- |
| Command: | `!lotto gain partage <bool>` |
| Description: | Share the jackpot between the winners or give the same jackpot to each winner, replace ``<bool>`` with ``true`` or ``false`` |

## Draw:
| Command: | Start |
| - | :- |
| Command: | `!lotto draw start` |
| Description: | Perform a manual Lotto draw |

| Command: | Start number |
| - | :- |
| Command: | `!lotto draw start <number>` |
| Description: | Force manual Lotto draw with a number choice use for the test |

| Command: | Auto |
| - | :- |
| Command: | `!lotto draw auto <bool>` |
| Description: | The automatic draw, replace ``<bool>`` with ``true`` for activate or ``false`` for descativate |

| Command: | Days |
| - | :- |
| Command: | `!lotto draw days <b> <b> <b> <b> <b> <b> <b>` |
| Description: | Change the automatic day draw (Sunday Monday Tuesday Wednesday Thursday Friday Saturday), replace ``<b>`` with ``true`` or ``false`` |

| Command: | Hour |
| - | :- |
| Command: | `!lotto draw hour <HH:mm>` |
| Description: | Set the Lotto draw time, replace ``<HH:mm>`` with your hour ex : ``06:00pm`` or ``18:00`` |

| Command: | Save |
| - | :- |
| Command: | `!lotto save` |
| Description: | Save all files |

| Command: | Reload |
| - | :- |
| Command: | `!lotto reload` |
| Description: | Reload all files |