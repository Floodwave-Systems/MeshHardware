# 2nd gen filters available in early 2027

# Key specs: 

PAssband: 915+/-13mhz

Insertion loss: ~2db

Connectors: IPEX/U.FL

Power handeling: 5W max LoRA (*)

Other features: Static bleed resistor on ANT port

## Test setup:
NanoVNA-H (ZeenKo), well warmed up and freshly calibrated. Ipex to SMA jumpers with ~25 insertions.

### Results:

Mehstastic Longfast: -1.6db

Meshcore US 62.5khz: -1.9db

Meshcore US Socal: -1.4db

LTE Band 5 Downlink: -15db

## License
This work is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License.

[![CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

**In plain English:** You are free to use and modify these designs for personal projects and to manufacture boards for yourself. However, you **may not** sell or distribute these designs or any boards made from them for any reason without my explicit written permission.

##

"*" The filter is rated at 1W dissipated which comes out to ~2.7-3w input power continuous wave within the pass band. Due to the construction of the filter element (it's a silver coated ceramic block with two percision holes in it) thermal stress is the first failure point we run into power wise vs a SAW filter that literally shakes itself apart when pushed over the rated input power regardless of duty cycle. At lora duty cycles these are in theory good to above 10W but I've only tested up to 5W. I recommend using these at 2W or less input power (if you have a station G3 go talk to nullrouten) but they wont be damaged if you do.
