# Arduino Car Robot

Dve samoriadiace autíčka na **Arduine**, ktoré sa vyhýbajú prekážkam.

| Súbor | Autíčko |
|---|---|
| `Car1.ino` | dva ultrazvukové senzory (dolný a horný), 4 relé na motory (dopredu/dozadu, vľavo/vpravo), bzučiak |
| `Car2.ino` | jeden ultrazvukový senzor na serve (rozhliadanie), PWM motor, rozpoznanie prevráteného vozidla |

## Knižnice

`Servo`, [`NewPing`](https://bitbucket.org/teckel12/arduino-new-ping), [`TimerFreeTone`](https://bitbucket.org/teckel12/arduino-timer-free-tone)
(Arduino IDE → Library Manager).

Piny sú definované na začiatku každého súboru.
