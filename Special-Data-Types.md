# Temperature Units

The IT Protocol has two separate mechanisms of carrying temperature information over the wire: a limited "legacy" temperature value and a higher-ranged "extended" temperature value. Most (modern?) heat pumps and systems seem to prefer the extended temperature and it is generally safe to only use the legacy temperature if the extended value is missing.

## Legacy Setpoint Temperatures

Legacy setpoint temperatures will have a binary value of `0x00` to `0x1F`, which spans the range of 16 to 31.5 degrees Celsius. 

A wire signal can be converted from a temperature value through the following code:

```python
def legacy_to_celsius(data):
    temp = (31 - data % 0x10)
    
    if data // 0x10 > 0:
        temp += 0.5
    
    return temp
```

It is not known if legacy systems also support fractional values - SWICago's library seems to imply that they do not.

## Legacy Current Temperatures

A couple packets report/use a special scale for "current temperature", otherwise known as "room temperature". Converting this to degrees Celsius can be done with the formula `10 + data`. Likewise, converting from degrees Celsius is `data - 10`. This temperature scale is constrained between 0x00 (10 degrees C) to 0x1F (41 degrees C). At present, no logic for fractional units has been detected.

The Kumo JavaScript file also notes a separate temperature scale called `room_temp`, which can be converted to Celsius with the formula `8 + data * 0.5`. This temperature is constrained from 8 to 39.5 degrees Celsius. The special value 0x00 represents any temperature less than or equal to 8 degrees Celsius, while the special value 0x3f represents any temperature greater than or equal to 39 degrees Celsius. While the Kumo docs claim this is used in favor of the above scale, it is unclear why observations do not match this.

## Enhanced Temperatures

Enhanced temperatures are far simpler to calculate, capable of being converted from the wire using the formula `(wire_data - 128) / 2`. Likewise, a temperature value can be converted to wire format using `(temp * 2) + 128`.

## Celsius/Fahrenheit Conversion

As many people may have noticed, Home Assistant and other applications taking care of the C-to-F conversion may end up off by a degree. Mitsubishi appears to use a custom lookup table to do these conversions, which has some inconsistencies like 86 F equaling 29.5 C.

It's suspected that this is caused by a limitation in the ability for certain hardware to properly convert units, leading to extremely imprecise rounding. The exact code to get this to work as expected in more sane environments is not currently known.

# Timestamps

Communication between the Kumo Cloud and MHK2 units will include certain timestamps spanned over four bytes. Mitsubishi encodes these in a bitfield in form `YYYYYY mmmm DDDDD HHHHH MMMMMM SSSSSS`. In the below chart, but 1 is the rightmost.

|Bits|Purpose|Notes|
|----|-------|-----|
|1-6|Second (0-59)|
|7-12|Minute (0-59)|
|13-17|Hour (0-23)|
|18-22|Day of Month (1-31)|
|23-26|Month (1-12)|
|27-32|Year (since 2017)|

Conversions can be done with the following code:

```python
def convert_date_time(dt):
    return (dt.year - 2017) << 26 | \
           (dt.month << 22) | \
           (dt.day << 17) | \
           (dt.hour << 12) | \
           (dt.minute << 6) | \
           (dt.second)

def from_magic(magic):
    seconds = magic & 63
    minutes = (magic >> 6) & 63
    hours = (magic >> 12) & 31
    days = (magic >> 17) & 31
    months = (magic >> 22) & 15
    years = (magic >> 26) + 2017
    return datetime.datetime(years, months, days, hours, minutes, seconds)
```

# Function Settings

Packet command types `0x1F` to `0x22` will encode function information in another bit-packed field, where the first bit is ignored, the second five bits are the setting code and the final two bits are the setting value, e.g. `X CCCCC VV`.

```python3
# assumes `data` is an array of bytes
def decode_setting(data):
    result = {}
    
    for b in data:
        if (b == 0x00) continue
        
        result[(b & 0x7C) >> 2] = b & 0x03
    
    return result
```

Function codes are constrained between 1 to 31, and values are constrained between 0 and 3. A full list of functions (and what they control) is available in [the MHK2 manual](https://mylinkdrive.com/USA/Controls/MHK2?product&categoryName=Controls) as well as the manual(s) for relevant indoor units. Note that some systems will shift their codespace up to 100 to 131, though this does not appear to actually cause any semantic difference.

A value of `0` appears to indicate a special "use default" value, but this has not yet been confirmed.