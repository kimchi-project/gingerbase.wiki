2.3.0 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | Fedora 25 | Ubuntu 16.10 | openSUSE 42.2 LEAP | CentOS 7 |
| ----------------------------- |:---------:|:------------:|:-------------:|:------------:|
|         **Build/Install**         |
| autogen                       | OK | OK | OK | OK |
| make                           | OK | OK | OK | OK |
| make check                     | [#162](https://github.com/kimchi-project/gingerbase/issues/162) | [#167](https://github.com/kimchi-project/gingerbase/issues/167) | [#160](https://github.com/kimchi-project/gingerbase/issues/160)  | [#158](https://github.com/kimchi-project/gingerbase/issues/158) |
| sudo make check                | [#158](https://github.com/kimchi-project/gingerbase/issues/158) | OK | [#159](https://github.com/kimchi-project/gingerbase/issues/159) | [#158](https://github.com/kimchi-project/gingerbase/issues/158) |
| make rpm / make deb            | OK | OK | OK | OK |
| rpm / deb install              | OK | OK | OK | OK |
| rpm / deb uninstall            | OK | OK | OK | OK |
| autogen from dist tarball     | OK | OK | OK | OK |
| make from dist tarball        | OK | OK | OK | OK |
| make check from dist tarball  | [#163](https://github.com/kimchi-project/gingerbase/issues/163) | OK | OK |[#151](https://github.com/kimchi-project/gingerbase/issues/151) |
| make rpm / deb from dist tarball    | OK | OK | OK | OK |
|      **Dashboard Tab**       |
| Reboot / Shutdown     | OK | OK | OK | OK |
| CPU stats             | OK | OK | OK | OK |
| Memory stats          | OK | OK | OK | OK |
| Network IO stats      | OK | OK | OK | OK |
| Disk IO stats         | OK | OK | OK | OK |
| Basic information     | OK | OK | OK | OK |
| Create debug report   | OK | OK | N/A | [#164](https://github.com/kimchi-project/gingerbase/issues/164) |
| Rename debug report   | OK | OK | N/A | OK |
| Delete debug report   | OK | OK | N/A | OK |
| Download debug report | OK | OK | N/A | OK |
| Perform action on multiple debug reports | OK | OK | N/A | OK |
|     **Updates Tab**     |
| Add new repository      | OK | OK | [#161](https://github.com/kimchi-project/gingerbase/issues/161) | OK |
| Edit repository (all fields)  | OK | [#165](https://github.com/kimchi-project/gingerbase/issues/165) | [#161](https://github.com/kimchi-project/gingerbase/issues/161) | OK |
| Enable/Disable repository     | OK | [#166](https://github.com/kimchi-project/gingerbase/issues/166) | [#161](https://github.com/kimchi-project/gingerbase/issues/161) | OK |
| Delete repository             | OK | OK | [#161](https://github.com/kimchi-project/gingerbase/issues/161) | OK |
| Perform action on multiple repositories | OK | OK | [#161](https://github.com/kimchi-project/gingerbase/issues/161) | OK |
| Update all packages | OK | OK | OK | OK |
| Update selected packages | OK | [#161](https://github.com/kimchi-project/gingerbase/issues/161) | [#161](https://github.com/kimchi-project/gingerbase/issues/161) |[#138](https://github.com/kimchi-project/gingerbase/issues/138)|
| Filter packages listed for update | OK | OK | OK | OK |