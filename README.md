# Times of the Day

A Home Assistant helper integration that exposes binary sensors indicating whether the current time falls within a specified range. Each sensor is defined by two boundaries, **after** and **before**, which can be a clock time or sun event (sunrise/sunset) with optional offsets.

This is a drop-in replacement for Home Assistant's built-in **Times of the Day** helper. It uses the same `tod` domain, so installing it in `custom_components` overrides the built-in integration. The difference: the built-in UI only supports fixed times, while this version adds sunrise/sunset boundaries and signed offsets to the UI (features the built-in integration only offers via YAML). Existing helpers created with the built-in UI keep working unchanged and gain the new fields the next time their options are edited.

## Features
- Supports both YAML and GUI configuration
- Boundaries can use fixed times or sun events
- Offsets allow adjusting triggers relative to sunrise or sunset

## Notes
- Because this overrides a built-in integration, Home Assistant logs a warning at startup that a custom `tod` integration is in use. This is expected.
- If the custom version is removed, helpers configured with a sunrise/sunset boundary will fall back to the stored fixed time under the built-in integration, so review them after removal.

## Development
This repository contains the core of the integration. To test changes in a Home Assistant environment, copy the `tod` directory to your `custom_components` folder in Home Assistant.

## License
MIT
