2.3.0 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | Fedora 25 | Ubuntu 16.10 | openSUSE 42.2 LEAP | CentOS 7 |
| ----------------------------- |:---------:|:------------:|:-------------:|:------------:|
|         **Build/Install**         |
| autogen                       | | | | OK |
| make                           | | | | OK |
| make check                     | | | | [#158](https://github.com/kimchi-project/gingerbase/issues/158) |
| sudo make check                | | | | [#158](https://github.com/kimchi-project/gingerbase/issues/158) |
| make rpm / make deb            | | | | OK |
| rpm / deb install              | | | | OK |
| rpm / deb uninstall            | | | | OK |
| autogen from dist tarball     | | | | OK |
| make from dist tarball        | | | | OK |
| make check from dist tarball  | | | |[#151](https://github.com/kimchi-project/gingerbase/issues/151) |
| make rpm from dist tarball    | | | | OK |
|      **Dashboard Tab**       |
| Reboot / Shutdown     | | | | |
| CPU stats             | | | | |
| Memory stats          | | | | |
| Network IO stats      | | | | |
| Disk IO stats         | | | | |
| Basic information     | | | | |
| Create debug report   | | | | |
| Rename debug report   | | | | |
| Delete debug report   | | | | |
| Download debug report | | | | |
| Perform action on multiple debug reports | | | | |
|     **Updates Tab**     |
| Add new repository      | | | | |
| Edit repository (all fields)  | | | | |
| Enable/Disable repository     | | | | |
| Delete repository             | | | | |
| Perform action on multiple repositories | | | | |
| Update all packages | | | | |
| Update selected packages | | | | |
| Filter packages listed for update | | | | |