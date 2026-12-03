# #ConnectFamiliesNow Public Datasets

For more background on the #ConnectFamiliesNow organizing, visit our [website](https://connectfamiliesnow.com/).
To see a heatmap representation of the current datasets, visit the [prison telecom data project](https://connectfamiliesnow.com/data?noredirect).

## The Data

You can download the CSV's with the latest rate data [here](https://github.com/Worth-Rises/PrisonJailTelecomData/tree/dev/2026/11-16-26).

To save a file: click on any file with a `.csv` extension, and in the upper right-hand corner, select "Copy raw contents". You can then paste into a Google Sheet, text file, or Excel. Or, from the upper right-hand menu, select "Raw", which takes you to a url ending in `.csv`. Use "Command + S" while viewing this page to save this file as a `.csv` extension.

The folders above represent the date when data was collected. Select a folder to view per-minute phone rates for incarcerated people at the state and county level.

The datasets contain per-minute rate information from the five major telecom vendors in the prison industry: Securus, ViaPath (formerly GTL), ICSolutions, Reliance Telephone, and Pay Tel (and Smart Communications, which is not scraped but added manually to include the New Mexico Corrections Department). Though vendors contract at the agency level, they report rates at a facility level. Facility rates are grouped by agency and classified as a state or county agency; independent cities are treated as counties. Jurisdictions whose current rates we can't verify are left off the map until they are confirmed.

Typically rates are consistent across the facilities in a single agency. Each jurisdiction is matched to a single facility — usually its main jail, or for states a regular state prison — and the dataset reports that facility's rates.

If multiple vendors reported a contract with a single agency, we confirmed the agency's telecom vendor either through their website, or via phone call if no information was publicly available. Only rate information for the confirmed vendor was kept in the final dataset.

Some counties send people to regional jails or state prisons and thus have no county-level facility of their own. These counties are added to the final dataset with the rates charged at the regional jail or state prison they use, so the dataset shows the rate that would be paid by any person incarcerated by that county.

Both in-state and out-of-state rates are collected and reported in the final datasets. As of the 2026-11-16 release, rates are reported as **per-minute** rates (`in_state_rate_per_min`, `out_state_rate_per_min`); earlier folders list the price of a 15-minute call.

## Notes
Because this data is scraped from private entities, it is updated and amended on a schedule we do not control. Our data represents telecom rates as those entities report them publicly.

ViaPath data after February 23, 2024 is corrected to account for a rounding error in the 1-minute prices posted on the ViaPath website. Data listed before February 23, 2024 for jurisdictions served by ViaPath could not be corrected, and might include minor inaccuracies resulting from extrapolation of 15-minute call price from rounded 1-minute price. 

This database reports one in-state and one out-of-state rate at each level (state, county). Some county-level facilities, however, have different rates for different in-state numbers (InterLATA and IntraLATA regions). These rates are not reflected in our database. 
