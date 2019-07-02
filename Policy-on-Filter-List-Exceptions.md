Brave ships a large number of filter rules to protect user privacy.  These come from many projects, including EasyList, EasyPrivacy and uBlock Origin, among others.

Sometimes these rules not only blocking tracking related resources, but also resources related to desirable / benign website functionality, causing websites to "break".  In those cases, Brave *may* add exception rules to allow some limited advertising and tracking resources, to "unbreak" a site.

This document outlines the Brave's general policy on when to create such how to tailor them, and for how long.

- If a tracking or advertising resource is only needed to "unbreak" a small number of sites, Brave will preference improving webcompat over both some risk of privacy loss on that site, and dedicating significant developer time to custom-build a narrower solution.
- If a tracking or advertising resource is needed to "unbreak" a large number sites (web-scale), Brave will preference dedicating developer or research resources to develop a narrow, privacy preserving solution.
- All privacy-risking resources excepted / allowed by Brave for web compatibility reasons will be tagged in Github so future solutions can improve the situation.

Ping pes@brave.com / @pes10k with questions.