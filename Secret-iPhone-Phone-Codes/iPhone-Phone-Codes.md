# iPhone dialer code dictionary

**As of iOS 27.3**

Read the symbols literally and keep leading zeros. **Call** and **Send** are buttons.

> [!CAUTION]
> For informational purposes only, use at your own risk. Some of these codes are DESTRUCTIVE and will actively mess things up.

### How This Info Was Gathered
Unlike other lists, all of this was found by directly decompiling iOS 27 and locating the codes in the iOS code itself. Therefore it should be fully up to date and correct as of 27.3. That doesn't mean that all of the codes actually *do* anything though.

## Find a code by format

| Pattern | Look up |
| --- | --- |
| [`*#06#` · `*#07#` · `*3001#12345#*`](#device-information-and-field-test) | Read-only lookups |
| [`**04` · `**05` · `5005` · `#*`](#sim-and-apple-manufacturer-codes) | SIM, Apple K00L and wireless diagnostics |
| [`*#SC#` · `*SC#` · `**SC` · `#SC#` · `##SC#`](#network-mmi-codes) | Network MMI codes |
| [`#31#` · `*31#` · `*67` · `*272` + destination](#prefixes-followed-by-a-destination) | One-call prefixes |
| [`*228` · `##…` · short numbers](#carrier-strings-and-special-numbers) | Carrier entries and special calls |
| [`0`–`5` · `10`–`29` · `AT+CHLD`](#submitted-digits-incoming-tones-and-bluetooth) | In-call commands |
| [Hold a key · `tel:` · SIM Toolkit](#held-keys-links-and-sim-input) | Other inputs |

## Device information and Field Test

| Input and trigger | What it does | Notes |
| --- | --- | --- |
| `*#06#` | Shows the IMEI for each SIM slot. | The last `#` opens **Device Info** automatically. No SIM required. |
| `*#07#` + Call | Shows the phone’s radio frequency (RF) exposure information. | When unlocked, it opens **Settings → General → Legal & Regulatory**. During setup or while locked, the text can appear in a pop-up. Requires a SAR value. No SIM needed. |
| `*3001#12345#*` + Call | Opens Field Test to show live signal strength and details of the connected cell. | Include the final star. No voice call is placed. |

### Radio measurements

Compare RSRP in dBm for signal strength. Other readings include RSRQ, SINR, cell ID, PCI, band, EARFCN or NR-ARFCN, bandwidth and MCC.

### Field Test history

The app keeps 30 days of readings. The export screen is inaccessible in 27.3. Live logging requires Verizon settings on an iPhone 16, 16 Plus, 16 Pro or 16 Pro Max. Its temporary file disappears on the next launch. Modems `mav10`, `mav13`, `mav16` and `mav17` use the older app.

## SIM and Apple manufacturer codes

### SIM PIN and PUK codes

| Input | What it does | Notes |
| --- | --- | --- |
| `**04*old*new*new#` | Changes the SIM PIN. | The final `#` submits the change. Three wrong PINs trigger a PUK request. |
| `**05*PUK*new*new#` | Unlocks a blocked SIM and sets a new PIN. | Use the carrier’s PUK. The final `#` submits it. **Ten wrong PUKs permanently disable the SIM.** |
| `**042*…#` / `**052*…#` | Leaves PIN2 unchanged. | iOS rejects both the change and unblock requests after checking the repeated PIN. |

#### PIN fields

Replace `old` with the current PIN and enter the same new PIN in both `new` fields. A permanently disabled SIM needs replacement by the carrier.

### Apple K00L (5005)

| Code | What it does | Notes |
| --- | --- | --- |
| `*#5005*74663#` + Call | Shows the phone number stored on the SIM. | The number can be blank or outdated after a number transfer. The PHONE code reads the MSISDN or CDMA MDN. |
| `*5005*5264#` | Selects the language of the SIM’s menus and messages. | LANG accepts two letters such as `en` or `fr`. Only participating SIMs respond. |
| `#5005*5264#` / `##5005*5264#` | Resets the SIM language selection. | The SIM must support language updates. |
| `*#5005*5264#` | Displays an empty prompt. | There is no local language lookup. |
| `*5005*86*number#` / `**5005*86*number#` | Changes the number the phone dials to reach voicemail. | Overwrites the GSM SIM entry used without Visual Voicemail. Get the correct number from the carrier first. |
| `*#5005*86#` | Sends a voicemail number query to the carrier. | iOS does not display the number stored on the SIM. |
| `*#5005*7672#` | Shows the SMS centre number used to send texts. | Only available locally on `Unknown.bundle`. |
| `**5005*7672*+number#` / `*5005*7672*+number#` | Sets the SMS centre number for outgoing texts. | Use the carrier’s number. Only `Unknown.bundle` supports local changes. |
| `##5005*7672#` | Erases the SMS centre number. | **Outgoing SMS stops until the correct number is restored.** |
| `*#5005*78283#` (STATE) | Requests a cellular log snapshot and prompts for a description. | **No file is saved by default.** The prompt can appear even when capture is off. The reply stays in the system log. |
| `*#5005*3867#` (DUMP) | Requests a cellular log snapshot without a prompt. | Requires active logging. No file is saved by default. |
| `*5005*3424#` (DIAG) | Requests installation of Apple’s modem and telephony logging profile. | Only during Setup Assistant. The profile survives restarts and expires after seven days. After setup the code goes to the carrier. |
| `#5005*3424#` / `**5005*3424#` | Removes the logging profile during setup. | After setup use **Settings → General → VPN & Device Management**. The `*#` and `##` variants are unhandled. |
| `*5005*25371#` | Saves “Test alerts allowed” without changing alert delivery. | Use **Test Alerts** in Settings. |
| `*5005*25370#` | Saves “Test alerts not allowed” without changing alert delivery. | No shipped alert type uses the stored preference. |
| `*#5005#` | Sends the string to the carrier as USSD. | It has no local function. |

#### Language settings

The `**` prefix also selects a language. iOS sends the lowercase ISO 639-1 code to SIM Toolkit.

#### SMSC availability

Only `Unknown.bundle` sets `AllowMMICommandSMSC` among the 683 bundles examined. With a named carrier bundle, the three SMSC operations go to the carrier as USSD.

#### Manufacturer codes

The `5005` family requires a SIM. STATE, DUMP and PHONE accept `*`, `#`, `*#`, `**` and `##`. The alert switches accept `*` and `**` but no shipped bundle sets `UseMMI`.

### Apple Wireless Diagnostics

| Code | What it does | Notes |
| --- | --- | --- |
| `#*362253293#` (ENABLEAWD) | Unlocks the three other wireless diagnostics commands in memory. | The flag clears when CommCenter restarts. Those commands still fail on this build. |
| `#*564234#` (LOGCFG) | Tries to log the metrics configuration but saves no file. | — |
| `#*782648#` (SUBMIT) | Tries to upload diagnostics but sends no metrics. | — |
| `#*468747#` (HOTSHP) | Tries to load a metrics profile but makes no change. | — |

#### Availability

LOGCFG, SUBMIT and HOTSHP always fail in the shipping build. Only system log entries remain.

### Saving and retrieving cellular logs

| Capture or location | What it provides | Notes |
| --- | --- | --- |
| [Apple’s logging profile](https://developer.apple.com/bug-reporting/profiles-and-logs/) | Enables modem tracing for STATE and DUMP. | Capture requires `BasebandTrace` or `SystemLogs`. Both are off by default. |
| Computer sync | Copies an existing cellular snapshot to the computer. | Sync within **three days**. Look for a dated `log-bb-` file in the device’s crash logs. |
| [A button-triggered sysdiagnose](https://podcasters.apple.com/assets/iOS-sysdiagnose-logging-instructions.pdf) | Collects a fresh modem snapshot in `logs/Baseband`. | Briefly press both volume buttons and the side button together. After about ten minutes, look for `sysdiagnose_…` in Analytics Data. |

#### Existing dumps

Analytics Data omits the Baseband subfolder. A new sysdiagnose doesn’t include a previously saved dump.

#### Mac

`~/Library/Logs/CrashReporter/MobileDevice/<iPhone name>/Baseband`

#### Windows iTunes

`%APPDATA%\Apple Computer\Logs\CrashReporter\MobileDevice\<iPhone name>\Baseband`

#### Microsoft Store iTunes

Replace `%APPDATA%` with `%LOCALAPPDATA%\Packages\AppleInc.iTunes_…\LocalCache\Roaming`. The Apple Devices folder is unconfirmed. These paths come from code and documentation.

#### On the phone

Open **Settings → Privacy & Security → Analytics & Improvements → Analytics Data** for a new sysdiagnose.

#### Privacy

Logs can include texts, phone numbers, call history, identifiers, IP addresses and recent locations. The research found no automatic upload. Feedback Assistant reports or authorized support sessions can attach a dump. Review it before sharing.

## Network MMI codes

### MMI syntax and operators

| Form | What it does | Notes |
| --- | --- | --- |
| `*#SC#` | Checks the current service setting. | Read-only. |
| `*SC#` | Turns the service on. | Uses the existing configuration. |
| `**SC*number#` | Registers a destination for the service. | The network stores the number. |
| `#SC#` | Turns the service off. | Deactivation is separate from deleting a saved number. |
| `##SC#` | Deletes the setting and its stored destination. | To use it again, register a new destination. |

#### Service codes

Replace `SC` with the service number, keeping leading zeros. Available forms depend on the service. These operations require a SIM and carrier support. Network changes follow the SIM to another phone.

### MMI service codes by number

| Dial string | What it does | Notes |
| --- | --- | --- |
| `*#002#` | Checks all call forwarding rules together. | On IMS, **All Calls** shows only the first rule. |
| `##002#` | Deletes all call forwarding rules on the line. | **Missed calls can stop reaching voicemail until you restore forwarding.** |
| `*#03#` | Sends the request to the carrier without revealing the password. | There is no password lookup. |
| `**03*330*old*new*new#` | Changes the call barring password. | Enter the new password twice. |
| `*#004#` | Checks forwarding when your line is busy, you don’t answer or your phone has no signal. | On IMS, **All Conditional Calls** shows only the first rule. |
| `*#21#` | Checks whether every incoming call is forwarded to another number. | Shown as **On All Calls**. |
| `*#30#` | Checks whether you can see callers’ numbers. | CLIP. Possible results are Enabled, Disabled, Not Available and Unknown. |
| `*#31#` | Checks whether your number is hidden from people you call. | For CLIR, Enabled means hidden and Disabled means shown. Other results are Network Controlled and Unknown. |
| `*#33#` | Checks whether all outgoing calls are blocked. | Read the **Voice** entry. |
| `*33*password#` | Blocks outgoing calls. | The carrier supplies the initial barring password. |
| `*#35#` | Checks whether all incoming calls are blocked. | Read the **Voice** entry. |
| `*#43#` | Checks whether call waiting is on. | Read **Voice** to see if you can get an alert for a second call while talking. |
| `*43#` | Turns on call waiting. | You can get an alert for a second call while talking. |
| `#43#` | Turns off call waiting. | You won’t get a second-call alert while talking. |
| `*#61#` | Checks where calls are forwarded when the phone rings but nobody answers. | Often the voicemail destination. The screen says **When Unanswered**. |
| `*#62#` | Checks where incoming calls are forwarded when your phone is off or has no signal. | Read-only. Under **When Unreachable**, **Forwards to** shows the number if your carrier supplies it. |
| `*#67#` | Checks where calls are forwarded when the line is busy. | Shown as **When Busy**. |
| `*#77#` | Checks whether the network can hide the number that answers a forwarded call. | The result shows whether this feature (COLR) is available. It can also say Unknown. |
| `*#99#` | Checks where calls are forwarded when the phone is not registered on the network. | Apple’s `NotRegistered` condition has a blank screen label. Support varies. |
| `*#300#` | Checks whether the network supplies the names of incoming callers. | CNAP. Results are Enabled, Disabled or Unknown. |
| `*#330#` | Checks for restrictions on incoming and outgoing calls together. | On IMS this can return only the rule for `*#33#`. |
| `*#331#` | Checks whether outgoing international calls are blocked. | — |
| `*#332#` | Checks whether international calls to countries other than home are blocked. | — |
| `*#333#` | Checks for blocks on all outgoing services. | On IMS this can return the same rule as `*#33#`. |
| `*#351#` | Checks whether incoming calls are blocked while roaming abroad. | — |
| `*#353#` | Checks for blocks on all incoming services. | On IMS this can return the same rule as `*#35#`. |

#### Forwarding results

These queries only read settings. Look for **Voice** and **Forwards to**. A carrier can confirm a rule without reporting its destination. For a complete check, query each condition separately.

#### Other network services

iOS sends the following hash-terminated service requests to the carrier as USSD.

`37` requests a callback when a busy line clears. `59` selects a subscriber profile. `66` redirects an incoming call. `75` and `750`–`754` select call priority.

`76` requests the connected number. `88` covers simultaneous calls. `96` requests transfer. `214` selects Follow Me. `360`–`363` cover user-to-user signaling.

### Service responses and voice-only queries

| Result or input | What it tells you | Notes |
| --- | --- | --- |
| Setting Interrogation Failed | The phone couldn’t retrieve a setting. | The service status is unknown. |
| Setting Interrogation Succeeded | The phone obtained a result for the query. | Identity has one value. Forwarding, waiting and barring have eight service classes. Missing classes appear as Disabled. |
| `*#43*11#` | Checks call waiting for voice calls only. | The suffix `*11` selects Voice. |
| `*#21**11#` | Checks unconditional forwarding for voice calls only. | The empty argument before `11` matters. |
| `*#35**11#` | Checks incoming call barring for voice calls only. | Use the empty password field. In `*#35*11#`, `11` is the first argument to service `35`. |

#### Service classes

For phone calls, read **Voice**. The other rows are Data, Fax, SMS, Sync Data Circuit, Async Data Circuit, Packet Access and Pad Access.

#### Network results

The modem sends the listed service queries to the network. AT&T and T-Mobile enable the IMS settings server (XCAP) in these bundles. Verizon’s bundle disables that route. On IMS only Voice can show Enabled, and `*#77#` and `*#300#` always fail.

#### Local results

The phone can answer `*#31#` locally when `SupportsCLIR` is false (148 bundles including AT&T), or `*#43#` when `SupportsCW` is false (146 bundles). Only `*#21#` and `*#30#` were observed on a phone among these queries.

## Prefixes followed by a destination

Append the destination without a space. For example, `#31#number` hides your number, while `*31#number` shows it.

| Prefix + destination | What it does | Notes |
| --- | --- | --- |
| `#31#` + number | Hides your number for this call. | Requires per-call caller ID restriction (CLIR). |
| `*272` + number | Requests priority for this call when the network is congested. | **Never use with 911.** It removes location information and gives no priority benefit on 911 calls. |
| `*31#` + number | Shows your number for this call even if you usually hide it. | Requires per-call CLIR. |
| `*67` + number | Requests caller ID blocking for one US call. | T-Mobile US and related MVNOs, Dish, Ting and Family Mobile set `CarrierSpecificCLIRPrefixCodes`. Other lines leave the digits to the network. |

### Priority calls

The carrier verifies [enrollment](https://www.cisa.gov/sites/default/files/2024-01/WPS_FAQ%20New%20Format_11.21.23.pdf) in [Wireless Priority Service](https://www.cisa.gov/sites/default/files/2023-09/GETS-and-WPS-Quick-Guide.pdf) for an eligible, non-prepaid line. It does not interrupt other subscribers’ calls. iOS asks before it holds or ends your other calls.

## Carrier strings and special numbers

**Do not test programming, emergency or test-build numbers.** Similar punctuation can have different effects. For example, `*#77#` checks whether the network can hide the number that answers a forwarded call. `*77` and `#77` can call state police.

### CDMA programming and SIM provisioning

| Code | What it does | Notes |
| --- | --- | --- |
| `##25327#` (CLEAR) | Resets the SIM’s CDMA provisioning. | Sprint and Sprint/Boost ISIM. **The SIM needs provisioning again.** |
| `##2539` | Opens the editor for the CDMA authentication key. | Claro Brazil only. A wrong key prevents authentication. |
| `##76255` | Opens the editor for the phone number and mobile identification number (MIN). | Appalachian, two Cellcom bundles and THC. Wrong values can disable service. |
| `##873283#` (UPDATE) | Requests fresh carrier settings for the SIM over the air. | Sprint and Sprint/Boost ISIM. Intended to restore data or messaging settings. |
| `*228` | Refreshes CDMA programming and the roaming list on supported lines. | Listed by 15 regional US carriers and Open Mobile in Puerto Rico. |
| `*228` / `*22899` on blocked lines | Stops before placing a call. | Verizon and related MVNOs, certain regional US carriers and Smart Belize. For overlapping `*228` rules, precedence is unclear. |

#### Programming

Leave key entry, number changes and resets to the carrier. `##2539` and `##76255` have no final hash.

### Carrier service codes

| Carrier code | What it does | Carrier |
| --- | --- | --- |
| `#225` | Calls the bill balance service. | Verizon |
| `#2455` | Calls the bill balance service. | Cellular South |
| `#3282` | Calls the data usage service. | Verizon |
| `#646` | Calls the minutes usage service. | Verizon and Cellular South |
| `#729` | Calls the bill payment service. | Cellular South |
| `#768` | Calls the bill payment service. | Verizon |
| `*08` | Calls Voice Connect. | AT&T |
| `*225#` | Checks the bill balance. | AT&T |
| `*3282#` | Checks data and messaging usage. | AT&T |
| `*646#` | Checks minutes used. | AT&T |
| `*729` | Calls the bill payment service. | AT&T |
| `*73` | Turns off call forwarding until it’s enabled again. | Verizon |
| `411` | Calls directory assistance. | Verizon |
| `611` | Calls customer service. | T-Mobile |

#### Carrier Services

In Settings, **[Carrier] Services** lists numbers supplied by the carrier. Menu entries ending in `#` use USSD. Other entries place calls. AT&T, T-Mobile (20-second timeout) and Telus enable IMS USSD.

#### Shipped menus

317 bundles contain 993 entries, including 385 star or pound codes. The US examples include `ATT_US`, `ATT_NR_US`, `Verizon_LTE_US` and related MVNO and Response bundles, and `TMobile_US`.

### Numbers dialed by iOS

| Number or sequence | What iOS uses it for | Notes |
| --- | --- | --- |
| `*72` / `*720`, `*90` / `*900`, `*92` / `*920`, `*68` / `*680`, `*730`, `*74` / `*740` | Applies changes to call forwarding or call waiting from Settings. | China Telecom in China and Macao. |
| `**21*` + number + `#` | Sets the destination for all incoming calls. | China Telecom Hong Kong and Smart Belize. Smart also stores `*21`. |
| `##21#` | Deletes the rule that forwards every incoming call. | China Telecom Hong Kong and Smart Belize. Smart also stores `#21`. |
| `**61*` + number + `#` | Sets the destination for calls you don’t answer. | China Telecom Hong Kong and Smart Belize. |
| `##61#` | Deletes the forwarding rule for calls you don’t answer. | China Telecom Hong Kong and Smart Belize. |
| `**62*` + number + `#` | Sets where calls go when your phone is off or has no signal. | China Telecom Hong Kong and Smart Belize. |
| `##62#` | Deletes the forwarding rule for when your phone is off or has no signal. | China Telecom Hong Kong and Smart Belize. |
| `**67*` + number + `#` | Sets where calls go when your line is busy. | China Telecom Hong Kong and Smart Belize. |
| `##67#` | Deletes the forwarding rule for a busy line. | China Telecom Hong Kong and Smart Belize. |
| `*43#` | Turns on call waiting from Settings. | China Telecom Hong Kong and Smart Belize. |
| `#43#` | Turns off call waiting from Settings. | China Telecom Hong Kong and Smart Belize. |
| `*86` or `*123` | Calls the line’s voicemail service. | Examples of `VoicemailPilotNumber`. 58 bundles use star or pound numbers. |
| `######` | Moves a call from another device to the iPhone. | AT&T and its MVNOs use this `CallTransferDialNumber`. |
| `+18032157801` | Moves a call from another device to the iPhone. | T-Mobile and its MVNOs. |
| `*99#`, `*110*181#`, `*838#`, `*320`, `*8486` | Gives you the carrier’s contact number for help enabling Personal Hotspot. | `TetheringPhoneNumber` supplies the contact shown in the prompt. |
| `*611`, `*144`, `*888`, `*8486` | Connects Apple Watch users to carrier support. | The carrier chooses `WatchCustomerServicePhoneNumber`. |

#### Forwarding and voicemail

Deleting a rule can stop the affected calls from going to voicemail. The carrier names identify where iOS uses these codes for switches in Settings.

#### Hotspot contacts

Celcom uses `*99#`, Beeline Russia `*110*181#`, Yota `*838#`, Cellcom Israel `*320` and Vivo Brazil `*8486`.

### Emergency numbers, test numbers and private calls

| Number | What it does | Notes |
| --- | --- | --- |
| `911` / `112` | Starts an emergency call. | Built in. Local bundles add other emergency numbers. |
| `*911` / `#911` | Starts an emergency call where the variant is enabled. | Ten bundles in Latin America and Thailand exclude `*911`. Two Colombian bundles exclude `#911`. |
| `000`, `08`, `110`, `999`, `118`, `119`, `120`, `122` | Can start an emergency call under a second built-in list. | When iOS uses this list is unclear. |
| `922` / `822` | Places an ordinary call on a retail phone. | On test builds, `922` tests emergency calling for T-Mobile and `822` is the default emergency test number. |
| `933` | Places an ordinary call on a retail phone. | Tests emergency texting on internal or carrier test builds. |
| `1116` / `4357` | Places an ordinary call on a retail phone. | Simulates a failed satellite SOS search only on test builds. |
| [`016`](https://www.lamoncloa.gob.es/serviciosdeprensa/notasprensa/igualdad/paginas/2026/telefono-016-que-es.aspx) | Calls Spain’s gender-violence helpline. | Omitted from Recents in the default Spanish bundle. |
| [`900 018 018`](https://www.educacionfpydeportes.gob.es/mc/sgctie/acoso-escolar.html) | Calls Spain’s school-bullying helpline. | Omitted from Recents in the default Spanish bundle. |
| `180` / `144` / `100` | Places a call without adding it to Recents on the listed carriers. | `180` on Claro and Vivo in Brazil. `144` on Movistar Argentina. `100` on Movistar Peru. |

#### Safety

**Never test emergency numbers or internal test numbers.** A retail phone can place a real call.

### Location-based short numbers

| Number | What it does | Area in the archived list |
| --- | --- | --- |
| `#677` | Calls the Ohio State Highway Patrol. | Ohio. |
| `#77` | Calls state police. | Maryland, New Jersey and Virginia. |
| `*11` | Calls the Pennsylvania Turnpike. | Also listed in Utah. The Utah destination is unspecified. |
| `*277` (CSP) | Calls the Colorado State Patrol. | Colorado. |
| `*347` (FHP) | Calls the Florida Highway Patrol. | Florida. |
| `*377` (DPS) | Calls the Texas Department of Public Safety. | Texas. |
| `*47` (HP) | Calls highway patrol. | Alabama, Kansas, Mississippi, North Carolina and South Carolina. |
| `*477` (GSP / ISP) | Calls the state patrol or state police. | Georgia or Idaho, depending on location. |
| `*55` | Calls highway patrol. | Arkansas, Missouri, Nebraska and Oklahoma. |
| `*582` (KTA) | Calls the Kansas Turnpike. | Kansas. |
| `*77` | Calls state police. | Maine, New Hampshire, Rhode Island and West Virginia. |
| `*999` | Places a location-routed call in Illinois. | The archive doesn’t name the agency. |

#### Location routing

T-Mobile US and 12 related bundles attach location to 33 short voice numbers. Wi-Fi Calling refuses these calls when its Location Services switch is off. The [May 2025 patrol list](https://web.archive.org/web/20250526211219/https://apps.mshp.dps.mo.gov/MSHPWeb/Publications/Brochures/documents/SHP-319.pdf) identifies the 12 numbers above. Availability can change. Use `911` for an emergency in the US.

#### Unconfirmed destinations

`*211`, `*311`, `*511` and `*711` may correspond to N11 lines. The other 17 destinations are unknown.

`*24`, `*27`, `*247`, `*394`, `*677`, `*733`, `*773`, `*2353`, `#88`, `#223`, `#673`, `#1776`, `#2121`, `#2273`, `#3333`, `#4444`, `#8573`.

#### Other carriers

AT&T and Verizon list only N11 numbers from `211` to `811`. Four rural US carriers add `*411`.

## Submitted digits, incoming tones and Bluetooth

The ordinary in-call keypad sends audible tones. Use the Phone dialer or Field Mode to send a command.

### Call control digits by call state

| Submitted digit | One call | Active + held | Active + ringing |
| --- | --- | --- | --- |
| `0` | Ends a held call. Leaves an active call alone. | Ends the held call. | Does nothing. |
| `1` | Puts the call on hold or resumes it. | Ends the active call. The other call stays on hold. | Ends the active call and answers the new one. |
| `2` | Puts the call on hold or resumes it. | Puts both calls on hold without switching. | Holds the active call and answers the new one. |
| `3` | No effect with one call. | Merges the calls into a conference. | Unconfirmed. |
| `4` | No effect with one call. | Asks the carrier to connect the other two people and disconnect you. | Unconfirmed. |
| `5` | Does nothing. Busy-line callback is unavailable. | Does nothing. | Does nothing. |
| `10`–`29` | Does nothing. | Does nothing. | Does nothing. |

#### Merge

**Both parties can hear you after a merge.** The screen can still show Hold, hide **Merge** and disable **Keypad**.

#### Transfer

The calls must be separate, non-emergency calls on the same line and SIP connection. A carrier can refuse silently.

#### Line support

The table covers VoLTE, 5G and Wi-Fi Calling. A SIM with both CDMA and GSM applications needs `SupportsSupplementaryServicesOverIMS`. An unsupported line may dial the digit as a phone number. On older 2G and 3G calls the modem handles `1`, `2` and `4`.

#### Other forms

Typed `1X` and `2X` have no effect. Redirecting a waiting call with `4*number` is unsupported.

#### Device observations

On AT&T and Google Fi, `1` toggled hold and `3` joined the audio on iOS 27.2.1. The `4` test showed no visible change. Results for `0` and `2` come from the code.

### Bluetooth commands and emergency operator keys

| Input | What it does | Who sends it |
| --- | --- | --- |
| `AT+CHLD=0` | Ends calls on hold. | Car or headset |
| `AT+CHLD=1` | Ends the current call and takes the other one. | Car or headset |
| `AT+CHLD=1x` | Ends call number x. | Car or headset |
| `AT+CHLD=2` | Holds the current call and switches to the other one. | Car or headset |
| `AT+CHLD=2x` | Splits call x out of a conference for a private conversation. | Car or headset |
| `AT+CHLD=3` | Merges the calls. | Car or headset |
| `AT+CHLD=4` | Does not transfer the calls. iOS refuses this Bluetooth request. | Car or headset |
| Incoming `0` | Stops the automatic crash or fall recording so the operator can listen. | Emergency operator only |
| Incoming `1` | Replays a shorter message with the caller’s location. | Emergency operator only |

#### Automatic emergency calls

Only the answering operator controls the recording. The US, Canada, Puerto Rico and Belgium enable these keys when the modem can receive tones. Modem-handled VoLTE also needs `EnableIncomingDTMF`. Otherwise the message repeats after five seconds. **Never call emergency services to test this.**

### Keypad and call screen controls

| Input during a call | What it does | Notes |
| --- | --- | --- |
| Tap **Keypad** and enter digits | Sends tones to the person or menu on the other end. | Use this for a voice menu. It doesn’t submit a call-control command. |
| **More → Add People → Keypad** | Opens the Phone dialer so you can submit a code while staying on the call. | Pick the line carrying the call, enter the code and press **Call**. |
| **Phone → Keypad** with two calls | Lets you submit a code even when iOS won’t allow a third call. | Open Phone directly. **Add People** is unavailable. |
| Hold **Keypad** for 3 seconds | Opens the hidden keypad for sending a code from the call screen. | Enter the code, tap the displayed digits four times and tap **Send**. The other person hears the tones. **Keep PINs and passwords off this keypad.** |
| Hold **Mute** for 3 seconds | Puts the current call on hold. | Use the full call screen. |

#### Hidden keypad

Field Mode requires **Send** even for `*#06#`. A pause of four seconds can insert a space. The IMEI lookup worked in on-device tests on 27.2.1 and 27.3.1.

#### Two SIMs

Field Mode uses **Settings → Cellular → Default Voice Line**. A command can fail silently during a cellular call on the other line. Use the Phone dialer to choose the line. IMEI works on either line. A call over Wi-Fi may also avoid the restriction.

## Held keys, links and SIM input

| Key or source | What it does | Notes |
| --- | --- | --- |
| Hold `0` | Inserts `+` for an international number. | Phone keypad. |
| Hold `1` | Calls voicemail. | Start with an empty dial field. |
| Hold `*` | Inserts a comma (`,`) to pause before sending more tones. | A pause excludes USSD. |
| Hold `#` | Inserts a semicolon (`;`) to wait until you tap to send the next tones. | A wait excludes USSD. |
| Emergency dialer | Accepts service codes or attempts an emergency call for other input. | Codes normally require the passcode. Only emergency numbers connect here. |
| `***` | Does nothing on the Emergency dialer. | Use **Medical ID** on the lock screen. |
| App or web link | Prompts before placing a call from a `tel:` link. | Applies to requests without Apple’s entitlement. |
| Forwarding link | Blocks the request and shows **Malicious Link Blocked**. | Manual entry is exempt from the link check. |
| App request on a mainland China model | Blocks the request if it contains `*` or `#`. | Applies to iPhones made for mainland China. |
| SIM Toolkit | Lets the SIM allow, block or replace a call destination. | Applies to VoLTE and Wi-Fi calls. The SIM can also start calls, texts and codes or send tones. |
| Siri or another app | Submits a number through the same dialing checks. | Includes Shortcuts, Contacts, Messages, Maps, FaceTime and CarPlay. |

### Lock-screen IMEI

An active SIM with `ShowIMEIsInLockScreen` may let `*#06#` skip the passcode. Only Saudi Arabia’s country bundle sets that flag. Whether iOS consults that bundle here remains unclear.

### Forwarding protection

The link filter checks `21`, `61`, `62`, `66`, `67`, `99`, `002`, `004`, `*72`, `*73` and carrier-specific forwarding codes.
