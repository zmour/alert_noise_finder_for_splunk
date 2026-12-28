# Alert Noise Finder for Splunk

**Download:** [alert_noise_finder_for_splunk-1.0.0.tgz](https://github.com/zmour/alert_noise_finder_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Finds the alerts that waste time: rules that fire like a clock, repeat themselves or fire together. Gives the advice and the hours to win. Splunk alerts and Enterprise Security.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: Nothing else. Enterprise Security is optional
- The 3D chart needs Splunk Cloud Platform 10.1.2507 or Splunk Enterprise 10.2, or later

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- The app needs the right to read the index _audit, which administrators have
- It gives advice and never changes a rule

## Third-party content

three.js (MIT), see LICENSES/three.txt

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Rhythm](.github/screenshots/2_rhythm.png)

![Sources](.github/screenshots/3_sources.png)

![Together](.github/screenshots/4_together.png)

![Guide](.github/screenshots/5_guide.png)
