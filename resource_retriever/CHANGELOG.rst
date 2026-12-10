^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package resource_retriever
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

3.9.4 (2026-12-09)
------------------
* Update cmake_minimum_required version and package version (`#124 <https://github.com/ros/resource_retriever/issues/124>`_) (`#125 <https://github.com/ros/resource_retriever/issues/125>`_)
  (cherry picked from commit b062d5f15131ac3f2f47c095cf650665e9b5bdea)
  Co-authored-by: Alejandro Hernández Cordero <ahcorde@gmail.com>
* Contributors: mergify[bot]

3.9.3 (2026-04-09)
------------------
* Removed python2 code (`#121 <https://github.com/ros/resource_retriever/issues/121>`_)
* Delete resource_retriever/setup.py (`#120 <https://github.com/ros/resource_retriever/issues/120>`_)
* Contributors: Alejandro Hernández Cordero, Michael Carlstrom

3.9.2 (2026-02-25)
------------------
* Use get_package_share_path (`#119 <https://github.com/ros/resource_retriever/issues/119>`_)
* Contributors: Alejandro Hernández Cordero

3.9.1 (2025-12-23)
------------------
* Updated deprecated ament_index_cpp API (`#118 <https://github.com/ros/resource_retriever/issues/118>`_)
* Contributors: Alejandro Hernández Cordero

3.9.0 (2025-09-10)
------------------
* removed libcurl_vendor package (`#116 <https://github.com/ros/resource_retriever/issues/116>`_)
* Contributors: Alejandro Hernández Cordero

3.8.2 (2025-07-01)
------------------

3.8.1 (2025-05-19)
------------------
* Removed deprecated code (`#113 <https://github.com/ros/resource_retriever/issues/113>`_)
* Contributors: Alejandro Hernández Cordero

3.8.0 (2025-04-25)
------------------

3.7.0 (2025-04-22)
------------------
* Fixed clang compile error (`#112 <https://github.com/ros/resource_retriever/issues/112>`_)
* Removed windows warnings (`#111 <https://github.com/ros/resource_retriever/issues/111>`_)
* Add a plugin mechanism to resource_retriever (`#103 <https://github.com/ros/resource_retriever/issues/103>`_)
* uniform  MinCMakeVersion (`#108 <https://github.com/ros/resource_retriever/issues/108>`_)
* Contributors: Alejandro Hernández Cordero, Michael Carroll, mosfet80

3.6.0 (2024-11-20)
------------------
* Stop using python_cmake_module. (`#94 <https://github.com/ros/resource_retriever/issues/94>`_)
* Contributors: Chris Lalancette

3.5.1 (2024-06-17)
------------------
* Allow spaces (`#100 <https://github.com/ros/resource_retriever/issues/100>`_)
* Contributors: Alejandro Hernández Cordero

3.5.0 (2024-04-26)
------------------

3.4.1 (2024-04-16)
------------------
* Update resource retreiver to use rule of five (`#95 <https://github.com/ros/resource_retriever/issues/95>`_)
* Use default ament_lint_auto (`#92 <https://github.com/ros/resource_retriever/issues/92>`_)
* Contributors: Chris Lalancette, Michael Carroll

3.4.0 (2023-12-26)
------------------
* Switch to target_link_libraries. (`#89 <https://github.com/ros/resource_retriever/issues/89>`_)
* Update to C++17 (`#88 <https://github.com/ros/resource_retriever/issues/88>`_)
* Contributors: Chris Lalancette

3.3.1 (2023-07-11)
------------------

3.3.0 (2023-04-28)
------------------

3.2.2 (2022-11-02)
------------------

3.2.1 (2022-09-13)
------------------

3.2.0 (2022-05-10)
------------------

3.1.0 (2022-03-01)
------------------
* Install headers to include/${PROJECT_NAME} (`#72 <https://github.com/ros/resource_retriever/issues/72>`_)
* Contributors: Shane Loretz

3.0.0 (2022-01-14)
------------------
* Fix include order for cpplint (`#69 <https://github.com/ros/resource_retriever/issues/69>`_)
* Update maintainers (`#66 <https://github.com/ros/resource_retriever/issues/66>`_)
* Remove the deprecated retriever.h header (`#63 <https://github.com/ros/resource_retriever/issues/63>`_)
* Contributors: Audrow Nash, Chris Lalancette, Jacob Perron

2.5.0 (2021-04-06)
------------------

2.4.2 (2021-03-18)
------------------

2.4.1 (2020-12-08)
------------------
* Throw exception if package name is empty (`#54 <https://github.com/ros/resource_retriever/issues/54>`_)
* Update maintainers (`#53 <https://github.com/ros/resource_retriever/issues/53>`_)
* Contributors: Alejandro Hernández Cordero, Jacob Perron

2.4.0 (2020-08-12)
------------------
* Add .hpp header and deprecate .h (`#51 <https://github.com/ros/resource_retriever/issues/51>`_)
* Add pytest.ini so local tests don't display warning (`#48 <https://github.com/ros/resource_retriever/issues/48>`_)
* Contributors: Chris Lalancette, Shane Loretz

2.3.2 (2020-06-03)
------------------

2.3.1 (2020-05-08)
------------------
* Import pytest before resource_retriever (`#45 <https://github.com/ros/resource_retriever/issues/45>`_)
* Use pytest instead of nose (`#44 <https://github.com/ros/resource_retriever/issues/44>`_)
* Contributors: Shane Loretz

2.3.0 (2020-04-30)
------------------
* Towards Quality Level 1 - Added common_linters and fixed tests  (`#43 <https://github.com/ros/resource_retriever/issues/43>`_)
* use ament_export_targets() (`#41 <https://github.com/ros/resource_retriever/issues/41>`_)
* Catch ament_index_cpp::PackageNotFoundError (`#32 <https://github.com/ros/resource_retriever/issues/32>`_)
* Contributors: Alejandro Hernández Cordero, Dirk Thomas, Shane Loretz

2.2.0 (2019-09-26)
------------------

2.1.1 (2019-05-08)
------------------
* Changed to export resource retriever and to enable hooks. (`#26 <https://github.com/ros/resource_retriever/issues/26>`_)
* Contributors: Steven! Ragnarök

2.1.0 (2018-06-21)
------------------
* Make sure to export the include directory for resource_retriever. (`#22 <https://github.com/ros/resource_retriever/issues/22>`_)
* Contributors: Chris Lalancette

1.12.3 (2017-03-27)
-------------------
* Fix C++11 to use set_directory_properties
* Make Shane and Chris the maintainers.
* Python3 compatibility (`#10 <https://github.com/ros/resource_retriever/issues/10>`_)
  * Replace urlgrabber with urllib[2]
  As urlgrabber is not supported for Python 3 replace it with either the built-in urllib (Python 2) or urllib2 (Python 3)
  * Use rospkg instead of system call for rospack
  * Add test for python functionality
  * Fix rospkg dependency definition
* Update URL in http test to something which exists (`#8 <https://github.com/ros/resource_retriever/issues/8>`_)
  * Update URL in http test to something which exists
* Contributors: Chris Lalancette, Mike Purvis, Ruben Smits

1.12.2 (2016-06-10)
-------------------
* fix failing build due to cmake error (`#6 <https://github.com/ros/resource_retriever/issues/6>`_)
* Contributors: Jackie Kay

1.12.1 (2016-06-10)
-------------------
* Fix warnings in test (`#5 <https://github.com/ros/resource_retriever/issues/5>`_)
  add spaces around ROS_PACKAGE_NAME
* Merge pull request `#4 <https://github.com/ros/resource_retriever/issues/4>`_ from DLu/kinetic-devel
  Add c++11 flag
* Contributors: David V. Lu!!, Jackie Kay, Steven Peters

1.12.0 (2016-03-23)
-------------------
* resource_retriever: adding missing dep
  Using the python resource_retriever requires the `python-urlgrabber` system dependency: http://rosindex.github.io/d/python-urlgrabber/
* Contributors: Jonathan Bohren

1.11.6 (2014-11-30)
-------------------

1.11.5 (2014-07-24)
-------------------

1.11.4 (2014-07-07)
-------------------

1.11.3 (2014-06-24)
-------------------

1.11.2 (2014-03-22)
-------------------

1.11.1 (2014-03-20)
-------------------

1.11.0 (2014-02-21)
-------------------

1.10.18 (2013-12-04)
--------------------
* add DEPENDS for kdl_parser
* Contributors: Ioan Sucan

1.10.16 (2013-11-18)
--------------------
* check for CATKIN_ENABLE_TESTING

1.10.15 (2013-08-17)
--------------------

* resource_retriever: install python package using setup.py
