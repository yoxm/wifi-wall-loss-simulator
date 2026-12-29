# Household Mbps & Wi-Fi Wall-Loss Simulator

Open `index.html` directly from disk. The HTML is the entire app. The same file can be hosted as an index page. It works offline, requires no account, and makes zero outbound requests or uploads after the document loads. The monitor shows browser connectivity and blocked connection attempts separately. Download and print actions stay on the device.

1. Enter concurrent activity and both plans’ regular monthly prices.
2. Move the wall and hop sliders. Pick a material, client band and wireless or wired backhaul.
3. Print the one-page checklist or export an audit JSON with your inputs, assumptions and calculated results.

The default four-person household uses 51.3 Mbps typical downstream and a modeled 65.8 Mbps burst. The modeled burst assumes two 25 Mbps stream bursts, 3.8 Mbps call download, 4 Mbps game traffic and 8 Mbps background traffic. The flat five-year comparison yields $3,000.00 before equipment or fees.

RF coefficients come from the locked episode dataset, informed by NISTIR 6055 and ITU-R P.2040-3. Its path-loss reference is 2.4, 5.2 and 6.0 GHz at 10 m. The client speed scale is illustrative, as are the shared-radio hop and delay figures. A cable or suitable MoCA 2.5 link bypasses the modeled relay path. The displayed room LAN ceiling can exceed the internet plan’s download ceiling.

From the episode root, run `node tools_src/test_tool.mjs` to check the content policy, self-contained source, script syntax and locked model.
