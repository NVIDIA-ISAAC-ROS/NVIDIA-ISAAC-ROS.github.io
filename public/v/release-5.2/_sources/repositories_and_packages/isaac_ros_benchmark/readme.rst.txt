:orphan:
:nosearch:

===========
|repo_name|
===========

Performance benchmarking for NVIDIA-accelerated Isaac ROS packages.

.. figure:: :ir_lfs:`<resources/isaac_ros_docs/repositories_and_packages/isaac_ros_benchmark/r2b_turtlebot_takeoff.gif>`
    :width: 800px
    :align: center

Overview
--------

.. include:: _snippets/overview.rst

-----------------------------------------------------------------------------------------------------------------------------

Documentation
-------------

Please visit the :doc:`Isaac ROS Documentation </repositories_and_packages/isaac_ros_benchmark/index>` to learn how to use this repository.

-----------------------------------------------------------------------------------------------------------------------------

Packages
--------

.. toctree::
    :maxdepth: 2
    :glob:

    isaac_ros_benchmark/index
    benchmarks/**/index

Latest
------

.. latest_update::

    .. include:: _snippets/updates.rst

Performance
-----------

.. include:: /performance/tables/isaac_ros_nodes.rst

.. include:: /performance/tables/isaac_ros_graphs.rst

Benchmark selection
-------------------

:ir_repo:`benchmark_catalog.json <isaac_ros_benchmark> <benchmark_catalog.json>`
lists runnable benchmark launcher names (without ``.py``) and platform
exclusions with reasons. Benchmarks added to the list run on all listed
platforms unless excluded. Remove obsolete benchmarks from it.
Exclusions apply to the listed hardware and current benchmark model configuration;
review memory-related exclusions when either changes.

List benchmarks for a platform:

.. code-block:: bash

   python3 scripts/benchmark_catalog.py --platform orin_nano

After installation, the equivalent command is
``ros2 run isaac_ros_benchmark benchmark_catalog.py --platform orin_nano``.

Direct benchmark launches do not apply these exclusions automatically. Use the
selection when choosing workloads for your hardware.

Run the selection tests with ``python3 scripts/test_benchmark_catalog.py``.

.. |repo_name| replace:: Isaac ROS Benchmark
