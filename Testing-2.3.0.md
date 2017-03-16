2.3.0 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | Fedora 25 | Ubuntu 16.10 | openSUSE 42.2 LEAP | CentOS 7 |
| ----------------------------- |:---------:|:------------:|:-------------:|:------------:|
|         **Build/Install**         |
| autogen                       | OK | | OK | OK |
| make                           | OK | | OK | OK |
| make check                     | [#162](https://github.com/kimchi-project/gingerbase/issues/162) | | #160  | [#158](https://github.com/kimchi-project/gingerbase/issues/158) |
| sudo make check                | [#158](https://github.com/kimchi-project/gingerbase/issues/158) | | #159 | [#158](https://github.com/kimchi-project/gingerbase/issues/158) |
| make rpm / make deb            | OK | | OK | OK |
| rpm / deb install              | OK | | OK | OK |
| rpm / deb uninstall            | OK | | OK | OK |
| autogen from dist tarball     | | | OK | OK |
| make from dist tarball        | | | OK | OK |
| make check from dist tarball  | | | |[#151](https://github.com/kimchi-project/gingerbase/issues/151) |
| make rpm from dist tarball    | | | OK | OK |
|      **Dashboard Tab**       |
| Reboot / Shutdown     | | | OK | OK |
| CPU stats             | | | OK | OK |
| Memory stats          | | | OK | OK |
| Network IO stats      | | | OK | OK |
| Disk IO stats         | | | OK | OK |
| Basic information     | | | OK | OK |
| Create debug report   | | | N/A | |
| Rename debug report   | | | N/A | |
| Delete debug report   | | | N/A | |
| Download debug report | | | N/A | |
| Perform action on multiple debug reports | | | N/A | |
|     **Updates Tab**     |
| Add new repository      | | | #161 | |
| Edit repository (all fields)  | | | #161 | |
| Enable/Disable repository     | | | #161 | |
| Delete repository             | | | #161 | |
| Perform action on multiple repositories | | | #161 | |
| Update all packages | | | OK | |
| Update selected packages | | | #161 | |
| Filter packages listed for update | | | OK | |