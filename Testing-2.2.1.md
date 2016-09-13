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

2.2.1 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | RHEL 7.2 | Fedora 24 | Ubuntu 16.04 | openSUSE 42.1 LEAP | CentOS 7 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|:------------:|
|         **Build/Install**         |
| autogen                       | OK | OK | OK |           | OK |
| make                          | OK | OK | OK |           | OK |
| make check                    | [#132](https://github.com/kimchi-project/gingerbase/issues/132) | [#131](https://github.com/kimchi-project/gingerbase/issues/131) [#132](https://github.com/kimchi-project/gingerbase/issues/132) | OK |           | [#131](https://github.com/kimchi-project/gingerbase/issues/131) [#132](https://github.com/kimchi-project/gingerbase/issues/132) |
| make rpm / make deb           | OK | OK | OK |           | OK |
| rpm / deb install             |      | OK | OK |           | OK |
| rpm / deb uninstall           |      | OK | OK |           | OK |
| autogen from dist tarball     | OK | OK | OK |           | OK |
| make from dist tarball        | OK | OK | OK |           | OK |
| make check from dist tarball  | [#132](https://github.com/kimchi-project/gingerbase/issues/132) |[#131](https://github.com/kimchi-project/gingerbase/issues/131) [#132](https://github.com/kimchi-project/gingerbase/issues/132)| OK |           | [#131](https://github.com/kimchi-project/gingerbase/issues/131) [#132](https://github.com/kimchi-project/gingerbase/issues/132) |
| make rpm from dist tarball    | OK |[#139](https://github.com/kimchi-project/gingerbase/issues/139)| OK |           | OK |
| service wokd start            | OK | OK | OK |           | OK |
|      **Dashboard Tab**       |
| Reboot / Shutdown     |      | OK | OK |           | [#133](https://github.com/kimchi-project/gingerbase/issues/133) |
| CPU stats             | OK | OK | OK |           | OK |
| Memory stats          | OK | OK | OK |           | OK |
| Network IO stats      | [#141](https://github.com/kimchi-project/gingerbase/issues/141) | OK | OK |           | OK |
| Disk IO stats         | [#141](https://github.com/kimchi-project/gingerbase/issues/141) | OK | OK |           | OK |
| Basic information     | OK | OK | OK |           | OK |
| Create debug report           | OK |  OK  | OK | (disabled) | OK |
| Rename debug report           | OK |  OK  | OK | (disabled) | OK |
| Delete debug report           | OK |  OK  | OK | (disabled) | OK |
| Download debug report         | OK |  OK  | OK | (disabled) | OK |
| Perform action on multiple debug reports | [#140](https://github.com/kimchi-project/gingerbase/issues/140) |[#140](https://github.com/kimchi-project/gingerbase/issues/140)| OK | (disabled) | OK |
|     **Updates Tab**     |
| Add new repository            | [#135](https://github.com/kimchi-project/gingerbase/issues/135) [#142](https://github.com/kimchi-project/gingerbase/issues/142) | OK | OK | (disabled) | [#135](https://github.com/kimchi-project/gingerbase/issues/135) |
| Edit repository (all fields)  | [Issue #122] (https://github.com/kimchi-project/gingerbase/issues/122) | [#122] (https://github.com/kimchi-project/gingerbase/issues/122) | [Issue #122] (https://github.com/kimchi-project/gingerbase/issues/122) | (disabled) | [#122] (https://github.com/kimchi-project/gingerbase/issues/122) |
| Enable/Disable repository     | [Issue #122] (https://github.com/kimchi-project/gingerbase/issues/122) [Issue #143] (https://github.com/kimchi-project/gingerbase/issues/143) |[#122] (https://github.com/kimchi-project/gingerbase/issues/122)| [Issue #122] (https://github.com/kimchi-project/gingerbase/issues/122) | (disabled) | [#122] (https://github.com/kimchi-project/gingerbase/issues/122) |
| Delete repository             | OK | OK | OK | (disabled) | OK |
| Perform action on multiple repositories | [#134](https://github.com/kimchi-project/gingerbase/issues/134) |[#134](https://github.com/kimchi-project/gingerbase/issues/134) | OK | (disabled) | [#134](https://github.com/kimchi-project/gingerbase/issues/134) |
| Update all packages |      |      | OK |       | [#137](https://github.com/kimchi-project/gingerbase/issues/137) |
| Update selected packages |      |      | [Issue #108] (https://github.com/kimchi-project/gingerbase/issues/108) |       | [#138](https://github.com/kimchi-project/gingerbase/issues/138) |
| Filter packages listed for update |      |      | OK |       | OK |