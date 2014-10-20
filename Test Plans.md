# General

Every version of Custom Wars will be tested by evaluating all test cases of the actual [**Test-Plan**](https://docs.google.com/spreadsheets/d/1S4fBImbD09PDPAAlhMTn6Lab-AekiY_HRGGPHwLvl0I/pubhtml). The first phase before release is the devolopment phase _(v. **X.YZ**99-b**W**, e.g. **0.3779-b1** as development version for the release version **0.38**)_ which implements the features of the next release. The build one _(b1)_ will be created after all features of the next version are implemented. This version will be tested by evaluating all test cases. All failed tests leads into a bugfixing phase. A new build will be created after all bugs are fixed _(e.g. 0.3799-b2)_. In this build we only re-test the failed test cases. This behaviour will be repeated until all test cases are completed with status **Fine**. 

After that we release the last build as pre version _(e.g. 0.38-p1)_. Unlike before, all test cases will be re-evaluated in this version to make sure that already completed tests aren't affected by the bugfixes done in the phases before. If some tests fails in the pre version, then another development build will be released. The behaviour from the last paragraph will be repeated. The release happens when all test cases of a pre version can be evaluated with the status **Fine**. This build will be release version, which will be uploaded into the _CW:T_ web page.

**Note:** The first development build can be directly used as release version if all test cases can be evaluated with the status **Fine** _(normally this will not happen)_, .

# Custom Wars: Tactics 0.3

* 0.3799-b1 _(coming soon)_
* 0.38-p1 _(coming soon)_

# Custom Wars: Tactics 0.4

# Custom Wars: Tactics 0.5

# Custom Wars: Tactics 0.6

# Custom Wars: Tactics 1.0