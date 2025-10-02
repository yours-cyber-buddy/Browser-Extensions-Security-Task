# Removal Log

This log documents the process of removing suspicious or unnecessary extensions, including reasoning and outcome.

| # | Extension Name                  | Reason for Removal                              | Date Removed | Notes                                  |
| - | ------------------------------- | ----------------------------------------------- | ------------ | -------------------------------------- |
| 1 | AutomaticCouponGeneratorRewards | Unknown developer, risky permissions            | 2025-10-02   | Removed immediately after review       |
| 2 | AmazonPriceDropper              | Unverified, broad permissions on shopping sites | 2025-10-02   | Could track shopping activity, removed |
| 3 | TrackAmazonProductsPriceOnline  | Broad access, untrusted source                  | 2025-10-02   | Similar to AmazonPriceDropper, removed |
| 4 | WeatherWidget                   | Fun widget but requests unnecessary permissions | 2025-10-02   | Removed to reduce attack surface       |

## Notes

* **Total Removed:** 4 extensions
* **Remaining Extensions:** Grammarly, Honey, FoxyProxy, Google Docs Offline
* **Lesson Learned:** Even seemingly harmless extensions (like a weather widget) can ask for excessive permissions. Always review developer credibility and permissions scope before installation.
