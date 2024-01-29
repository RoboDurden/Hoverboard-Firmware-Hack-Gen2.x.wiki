## Download

it is very annoying to download anything from [st official website](https://www.st.com/en/development-tools/stsw-link004.html#get-software), so please download it from [here](https://stm32-st-link-utility.software.informer.com/download/) it is verified to work.

## driver

the new version of st link utilities have the correct st link drivers included so just install it when you are asked to

## unlock

if this is your first time flashing the board, it is probably locked, when you press connect in st link utilities it will say read flash failed disable readout protection and retry

![abdosalm_1-1691592707345](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/bddf57de-b609-473b-b5da-749237c66786)

now go to target/option bytes and select disable readout protection

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/da40b007-56bf-4ed1-a5c8-8d9dd9016a4a)
![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/b66c0263-78af-4bbd-8755-8c840103271d)

after you press apply it will error says option byte write failed please reset target

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/fc810616-9eec-4936-97ec-ddbf9ec8ad04)


but it actually is succeded so do not reset just press connect again and now it will read the flash which is all `ffff` because it is erased after unlock

## flashing

press the ![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/938f10ce-cb48-4064-b008-7d7b7ae4c96c) button to open your hex or bin file, it should display a popup says the file is not downloaded to target do you want to do it, just confirm it and the flashing is complete.

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/ebbc2c54-57c0-4d88-83b6-c7f42a034dc0)
![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/083cb76d-d790-41e6-9138-6f71c6bf6b9e)


if you did not see the popup you can try to upload ![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/d403d765-cc1e-4935-90ab-095a48ec3e3e) manually, but it will most likely fail, because again the latest st link utilities is bugged, see [issues](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/wiki/Flash-via-StLink-Utilities/_edit#issues) to resolve it.

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/b766ee7f-49ef-4f04-8adf-7840988713a0)


## issues

the latest version of st link utilities have problem connecting to stlink, if you faced the same issue, pplease download this version insted

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/c7d76b25-6869-45a9-84a9-530ce8ee46c6)

warning: use the stlink driver from latest version, or you will encounter a bug in windows that says the driver is not signed even when testsigning is on. 









