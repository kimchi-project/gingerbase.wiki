2.3.0 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | Fedora 25 | Ubuntu 16.10 | openSUSE 42.2 LEAP | CentOS 7 |
| ----------------------------- |:---------:|:------------:|:-------------:|:------------:|
|         **Build/Install**         |
| autogen                       | | | OK | OK |
| make                           | | | OK | OK |
| make check                     | | | #160  | [#158](https://github.com/kimchi-project/gingerbase/issues/158) |
| sudo make check                | | | #159 | [#158](https://github.com/kimchi-project/gingerbase/issues/158) |
| make rpm / make deb            | | | OK | OK |
| rpm / deb install              | | | OK | OK |
| rpm / deb uninstall            | | | OK | OK |
| autogen from dist tarball     | | | OK | OK |
| make from dist tarball        | | | OK | OK |
| make check from dist tarball  | | | |[#151](https://github.com/kimchi-project/gingerbase/issues/151) |
| make rpm from dist tarball    | | | OK | OK |
|      **Dashboard Tab**       |
| Reboot / Shutdown     | | | OK | |
| CPU stats             | | | OK | |
| Memory stats          | | | OK | |
| Network IO stats      | | | OK | |
| Disk IO stats         | | | OK | |
| Basic information     | | | OK | |
| Create debug report   | | | N/A | |
| Rename debug report   | | | N/A | |
| Delete debug report   | | | N/A | |
| Download debug report | | | N/A | |
| Perform action on multiple debug reports | | | N/A | |
|     **Updates Tab**     |
| Add new repository      | | | | |
| Edit repository (all fields)  | | | | |
| Enable/Disable repository     | | | | |
| Delete repository             | | | | |
| Perform action on multiple repositories | | | | |
| Update all packages | | | | |
| Update selected packages | | | | |
| Filter packages listed for update | | | | |