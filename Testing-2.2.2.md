<style>
    blocker {
    background-color: rgb    ;
}
    minor {
    background-color: rgb    ;
}
    pass {
    background-color: rgb    ;
}
</style>

2.2.2 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

This table is copied from 2.2.1 . Please, make sure that old issues are solved.


| Item                          | RHEL 7.2 | Fedora 25 | Ubuntu 16.10 | openSUSE 42.1 LEAP | CentOS 7 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|:------------:|
|         **Build/Install**         |
| autogen                       | OK | OK | OK | OK | OK |
| make                          | OK | OK | OK | OK | OK |
| make check                    |    | [Issue #154 ](https://github.com/kimchi-project/gingerbase/issues/154) | OK | OK | OK |
| make rpm / make deb           | OK | OK | OK | OK | OK |
| rpm / deb install             | OK | OK | OK | OK | OK |
| rpm / deb uninstall           | OK | OK | OK | OK | OK |
| autogen from dist tarball     | OK | OK | OK | OK | OK |
| make from dist tarball        | OK | OK | OK | OK | OK |
| make check from dist tarball  |    | [Issue #151 ](https://github.com/kimchi-project/gingerbase/issues/151) | OK |    | [Issue #151 ](https://github.com/kimchi-project/gingerbase/issues/151) |
| make rpm from dist tarball    | OK |[#139](https://github.com/kimchi-project/gingerbase/issues/139)| OK | OK | OK |   
| service wokd start            | OK | OK | OK | OK  | OK |
|      **Dashboard Tab**       |
| Reboot / Shutdown     | OK | OK | OK | OK | [#133](https://github.com/kimchi-project/gingerbase/issues/133) |
| CPU stats             | OK | OK | OK | OK | OK |
| Memory stats          | OK | OK | OK | OK | OK |
| Network IO stats      | [#141](https://github.com/kimchi-project/gingerbase/issues/141) | OK | [#141](https://github.com/kimchi-project/gingerbase/issues/141) | OK | OK |
| Disk IO stats         | [#141](https://github.com/kimchi-project/gingerbase/issues/141) | OK | [#141](https://github.com/kimchi-project/gingerbase/issues/141) | OK | OK |
| Basic information     | OK | OK | OK | OK  | OK |
| Create debug report           | OK |  OK  | OK | (disabled) | OK |
| Rename debug report           | OK |  OK  | OK | (disabled) | OK |
| Delete debug report           | OK |  OK  | OK | (disabled) | OK |
| Download debug report         | OK |  OK  | OK | (disabled) | OK |
| Perform action on multiple debug reports | OK | OK | OK | (disabled) | OK |
|     **Updates Tab**     |
| Add new repository            | [#135](https://github.com/kimchi-project/gingerbase/issues/135) [#142](https://github.com/kimchi-project/gingerbase/issues/142) | OK | [#142](https://github.com/kimchi-project/gingerbase/issues/142) | (disabled) | OK |
| Edit repository (all fields)  | [#122] (https://github.com/kimchi-project/gingerbase/issues/122) | [#155] (https://github.com/kimchi-project/gingerbase/issues/155) | OK | (disabled) | [#152] (https://github.com/kimchi-project/gingerbase/issues/152)|
| Enable/Disable repository     | [#122] (https://github.com/kimchi-project/gingerbase/issues/122) [#143] (https://github.com/kimchi-project/gingerbase/issues/143) |[#122] (https://github.com/kimchi-project/gingerbase/issues/122)| [#157](https://github.com/kimchi-project/gingerbase/issues/157) | (disabled) | OK |
| Delete repository             | OK | OK | OK | (disabled) | OK |
| Perform action on multiple repositories | [#134](https://github.com/kimchi-project/gingerbase/issues/134) |[#134](https://github.com/kimchi-project/gingerbase/issues/134) | [#134](https://github.com/kimchi-project/gingerbase/issues/134) | (disabled) | [#153](https://github.com/kimchi-project/gingerbase/issues/153) |
| Update all packages | OK | OK | OK | OK | OK |
| Update selected packages | OK | OK | [#138](https://github.com/kimchi-project/gingerbase/issues/138) | OK | OK |
| Filter packages listed for update | OK | OK | OK | OK | OK |