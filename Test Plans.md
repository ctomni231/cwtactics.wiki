# General

* [**Template**](https://docs.google.com/spreadsheets/d/1S4fBImbD09PDPAAlhMTn6Lab-AekiY_HRGGPHwLvl0I/pubhtml)

Every version of Custom Wars will be tested by evaluating the active test plan. The follwing steps will be done for devolopment versions _(v. X.YZ99-W, e.g. 0.3779-b1 as development version for the release version 0.38)_. The first version of a development will be tested completely. All failed tests leads into a fixing of the busg which leads into the failed test cases. A new build will be release after the bugfixing phase is done _(e.g. 0.3799-b2)_. Only the failed test cases will be retested in this build. This behaviour will be repeated until all test cases are completed with status **Fine**. The last build will be released as pre version _(e.g. 0.38-p1)_. Unlike before, all test cases will be re-evaluated in this version to make sure that already completed tests aren't affected by the bugfixing phase. If some tests fails in the pre version then another development build will be released which fixes the failed tests. The behaviour from above will be done again. The release happens when all test cases of a pre version can be evaluated with the status **Fine**. This build will be uploaded to the _CW:T_ web page.

**Note:** If the first development build of a new version raises no failing tests _(this should not happen in a normal case :'D )_, then it will be directly used as release version.

# Custom Wars: Tactics 0.3

* 0.3799-b1 _(coming soon)_
* 0.38-p1 _(coming soon)_

# Custom Wars: Tactics 0.4

# Custom Wars: Tactics 0.5

# Custom Wars: Tactics 0.6

# Custom Wars: Tactics 1.0