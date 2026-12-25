# Rogue Trader VR 1.0 - English

**VoiceAttack 1.15** · [RogueTraderVR-EN.vap](RogueTraderVR-EN.vap) · [↩ ES / EN](../README.md)

## Import and test the profile

1. Open the profile file on GitHub and select **Download raw file**. If you downloaded the ZIP, extract it and look in **EN**. Keep the **.vap** extension.
2. On the VoiceAttack main screen, press **Alt + I** or open the multifunction menu and choose **Import Profile**. Select the file and confirm the import.
3. Select **Rogue Trader VR 1.0 - English** in the profile list. If it is already listed, use it directly. Importing it again may create a duplicate.
4. Check that VoiceAttack is listening to the correct microphone and using an English speech recognizer. Selecting a profile does not change the recognizer language.
5. With the game in the foreground during exploration, say **Map**. Check the VoiceAttack log for the recognized command and confirm that the map opens. Try **Select all** outside menus.

> **Before playing** · Pause, End turn, Loot all and Continue all send **Space**. The game decides what happens. Saying “Pause” during combat may end your turn. Say “Option one” through “Option ten” only when you intend to choose a reply. “Skip scene” sends Enter immediately.

Each command sends a single 0.2-second key press to the **WH40KRT** process. Numbers use the keyboard’s top row. The profile does not read text aloud, change the mod’s voice settings or remap game controls.

## Management

| Voice command | Key |
| --- | --- |
| Inventory | I |
| Character | C |
| Upgrades | U |
| Journal | J |
| Map | M |
| Encyclopedia | L |
| Colonies | Y |
| Cargo | B |
| Ship | V |
| Formation | N |
| Combat log | P |
| Search | Ctrl + F |
| Next tab | Shift + E |
| Previous tab | Shift + Q |
| Next character | Shift + D |
| Previous character | Shift + A |

## Selection

| Voice command | Key |
| --- | --- |
| Select all | Backspace |
| Party | Backspace |
| Unit one | Alt + 1 |
| Unit two | Alt + 2 |
| Unit three | Alt + 3 |
| Unit four | Alt + 4 |
| Unit five | Alt + 5 |
| Unit six | Alt + 6 |

## Exploration and combat

| Voice command | Key |
| --- | --- |
| Pause | Space |
| End turn | Space |
| Loot all | Space |
| Highlight | Tab |
| Follow | F |
| Hold position | H |
| North | Ctrl + X |
| Speed up | T |
| Rotate zone | R |
| Interface | Ctrl + F11 |

## Dialogue

| Voice command | Key |
| --- | --- |
| Continue | Space |
| Option one | 1 |
| Option two | 2 |
| Option three | 3 |
| Option four | 4 |
| Option five | 5 |
| Option six | 6 |
| Option seven | 7 |
| Option eight | 8 |
| Option nine | 9 |
| Option ten | 0 |
| Skip scene | Enter |

## VR mod

| Voice command | Key |
| --- | --- |
| VR menu | F1 |
| Frame Gen | F13 |
| Apex | F14 |
| Optical | F15 |
| Markers | F16 |
| Processing | F17 |
| Multiplier | F18 |

## VR controls and troubleshooting

- **Frame Gen, Apex and Optical** control NVIDIA Frame Generation, APEX Large and OFXR respectively. When the engine is already loaded, the command toggles pause and resume. Choosing another supported engine may require restarting the game. Repeat a pending selection to cancel it.
- **Markers** toggles markers. **Processing** and **Multiplier** cycle through supported values. Check the headset notification and restart if prompted. VoiceAttack sends F13 through F18 as virtual keys.
- **If speech is not recognized**, check the recognizer language, microphone, active profile and listening state. Say the phrase as listed without a prefix.
- **If a phrase is recognized but nothing happens**, try the physical key where available. Check custom bindings, the WH40KRT target and game focus. For mod commands, wait until loading finishes and leave the editor. Highlight sends a short tap of Tab.
- **If you changed a binding**, edit the corresponding keystroke in VoiceAttack. To stop using the profile, select another one or turn off listening.
