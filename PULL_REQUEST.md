# Fix Incorrect Home Assistant Icon Mappings

## Summary
This PR corrects several incorrect Home Assistant weather condition mappings in the `Icon.ha_icon` property that don't align with the official WeatherFlow Cloud API documentation.

## Problem
The current mappings cause weather forecasts to display overly severe or incorrect conditions in Home Assistant:
- **"pouring"** appears for 20% chance of rain (should be **"rainy"**)
- **"hail"** appears for sleet conditions (should be **"snowy-rainy"**)
- Non-standard **"windy-variant"** used instead of **"windy"**
- **"lightning"** used instead of **"lightning-rainy"** for thunderstorms

## Changes Made

| Icon Value | Before | After | Reason |
|------------|--------|-------|--------|
| `POSSIBLY_RAINY_DAY` / `POSSIBLY_RAINY_NIGHT` | `"pouring"` | `"rainy"` | Low probability rain should not show as "pouring" |
| `POSSIBLY_SLEET_DAY` / `POSSIBLY_SLEET_NIGHT` | `"hail"` | `"snowy-rainy"` | Mixed precipitation, not hail |
| `SLEET` | `"hail"` | `"snowy-rainy"` | Align with Home Assistant standards |
| `THUNDERSTORM` | `"lightning"` | `"lightning-rainy"` | Thunderstorms involve rain |
| `WINDY` | `"windy-variant"` | `"windy"` | Use standard HA condition |

## Documentation Reference
These changes align with the official WeatherFlow Cloud API documentation:
https://weatherflow.github.io/Tempest/api/swagger/

## Testing
- Verified mappings match official WeatherFlow documentation
- Tested in Home Assistant weatherflow_cloud integration
- Confirmed "possibly-rainy" conditions now correctly display as "rainy" instead of "pouring"

## Impact
- Fixes confusing weather displays in Home Assistant
- Aligns library with official API documentation
- Benefits all Home Assistant users of weatherflow4py

## Related Issue
This addresses incorrect condition severity that was causing user confusion in the Home Assistant weatherflow_cloud integration.
