**NOTE**: Incomplete

Event reference:

| Magic       | Label       | Pseudo-code                                                                                                                   | Description                                                     | Args                                                                                     |
|-------------|-------------|-------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|------------------------------------------------------------------------------------------|
| 00          | START       | func START ()                                                                                                                 | Execute from this point when the stage is loaded.               | (none)                                                                                   |
| 09          | GAME_EVENT  | func GAME_EVENT (Balls: [%BallsEasy%, %BallsNormal%, %BallsHard%], Credits: [%CreditsEasy%, %CreditsNormal%, %CreditsHard%])  | Set the number of balls/credits for this stage.                 | RespawnBalls, BallsEasy, CreditsEasy, BallsNormal, CreditsNormal, BallsHard, CreditsHard |
| GE: 08      | (none)      | GameEvent(SetMission, JA.MSG[%MissionID%], %StatusFlag%                                                                       | Sets the state of the mission specified.                        | MissionID, StatusFlag                                                                    |
| SQE: 00     | (none)      | SequenceEvent(VideoEvent, Filename: IPUN[%FmvId%], %Randomize%, %RandomizerSeed%)                                             | Plays a video clip specified                                    | FmvId, Randomize, RandomizerSeed                                                         |
| SQE: 04     | (none)      | SequenceEvent(BgmEvent, Filename: SEQN[%SequenceId%])                                                                         | Starts a background music track.                                | SequenceId                                                                               |
| GE: 06      | (none)      | GameEvent(SetSpawn, AreaCode: KUIDX[%SpawnId%])                                                                               | Teleports the ball to the area specified                        | SpawnId, ???                                                                             |
| SQE: 07     | (none)      | GameEvent(ScreenFade, %FadeOut%, %NumTicks%)                                                                                  | Plays a fade transition.                                        | FadeOut, NumTicks                                                                        |
| 08          | (none)      | end                                                                                                                           | Marks the end of a function/loop                                | (none)                                                                                   |
| 00          | RESET_EVENT | func RESET_EVENT ()                                                                                                           | Execute from this point when the stage is loaded or reset.      | (none)                                                                                   |
| BE: 0A@+8   | (none)      | BallEvent(ToggleLight, AreaCode: KUIDX[%AreaCode%], %ObjectId%, %FlashType%)                                                  | Toggle a mission hexagon light on/off.                          | AreaCode, ObjectId, FlashType                                                            |
| SQE: 0A     | (none)      | SequenceEvent(SwitchArea, FromAreaCode: KUIDX[%AreaCode%], %Variation%)                                                       | Switch one area with another (e.g. freeze over mission).        | AreaCode, Variation                                                                      |
| SQE: 0E     | (none)      | SequenceEvent(GuideSfxEvent, Filename: INTN[%SoundId%])                                                                       | Play a voice sound effect.                                      | SoundId                                                                                  |
| SQE: 09     | (none)      | SequenceEvent(CameraSequence, Filename: CAMN[%CameraId%])                                                                     | Switch camera sequence.                                         | CameraId                                                                                 |
| SQE: 05     | (none)      | SequenceEvent(MuteEvent, ???)                                                                                                 | Mutes music.                                                    | ??? (maybe volume?)                                                                      |
| SQE: 02     | (none)      | SequenceEvent(SfxEvent, %SoundID%)                                                                                            | Plays a sound effect (SoundId is the program ID from SE_*.HD)   | SoundId                                                                                  |
| SQE: 06     | (none)      | SequenceEvent(ResetBgm)                                                                                                       | Restarts background music (e.g. after playing an FMV).          | (none)                                                                                   |
| TE: 06      | (none)      | TextEvent(BonusEvent, %Points%, Font: FNTN[%FontId%], Message: JA.MSG[%MsgId%])                                               | Increments score and shows the bonus points text.               | Points, FontId, MsgId                                                                    |
| SQE: 0D     | (none)      | SequenceEvent(WonderfulSequence, %DisplayText%, JA.MSG[%MsgId%])                                                              | Displays an overlay on the screen, such as the "WONDERFUL" text | DisplayText, MsgId                                                                       |

## Magic notation

If the magic is simply notated as a two digit hex byte, the event would start out with those two bytes followed by 3 zeroes, e.g. 08 00 00 00.

If the event type is specified, the first byte is equal to event type value (see event types list), followed by 32 bytes that may or may not contain the label. The next byte is equal to the hex number after event type (e.g. if magic is notated as "SQE: 05" with no label, the first bytes of the event are 0E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 05 00 00 00).

If the @ symbol is used, that means the location of the specified hex number is offset by n number of bytes. So @+8 would mean that the hex number is actually located 8 bytes higher than the regular offset.

Event types:
* GE = 09 (Game event)
* TE = 0A (Text event)
* BE = 0C (Ball event)
* SQE = 0E (Sequence event)
