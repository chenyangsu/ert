Running ERT
===========

Graphical user interface (GUI)
------------------------------

.. argparse::
   :module: ert.__main__
   :func: get_ert_parser
   :prog: ert
   :path: gui

.. _one_gui_per_storage:

One GUI per storage folder
~~~~~~~~~~~~~~~~~~~~~~~~~~

Only one ERT GUI can use a storage folder, set by :ref:`ENSPATH <enspath>`, at
a time. This also applies to different configuration files that share an
ENSPATH. For example, ``poly.ert`` and ``poly_new.ert`` in the same folder share
the default storage folder ``storage`` when neither sets ENSPATH. While
``ert gui poly.ert`` is open, running

.. code-block:: shell

   ert gui poly_new.ert

prints an error and exits without opening a window:

.. code-block:: text

   Error: Server already running for project at /home/alice/poly_example/storage: another process holds the lock file /home/alice/poly_example/storage/ert_server.lock (created by user alice)
   Cannot connect to storage service because it is already running.

Close the open ERT GUI before you start ERT again with a configuration that
uses the same storage folder. To have both GUIs open at the same time, set a
different ENSPATH in one of the configuration files.

ERT deletes the lock file when it closes, so the user named in the message is
normally the user whose ERT is using the storage folder. A lock file left
behind by an ERT that crashed or was killed does not stop ERT from starting,
unless the file belongs to another user and you cannot write to it. ERT then
stops with a permission error that names the lock file and its creator. Make
sure that no ERT is using the storage folder before you delete the lock file.

Command line interface (CLI)
----------------------------

The following sub commands can be used in order to use ERT's command line interface.
Note that different sub commands may require different additional arguments.

Test run
~~~~~~~~

.. argparse::
   :module: ert.__main__
   :func: get_ert_parser
   :prog: ert
   :path: test_run

Ensemble experiment
~~~~~~~~~~~~~~~~~~~

.. argparse::
   :module: ert.__main__
   :func: get_ert_parser
   :prog: ert
   :path: ensemble_experiment

ES MDA
~~~~~~

.. argparse::
   :module: ert.__main__
   :func: get_ert_parser
   :prog: ert
   :path: es_mda

Workflow
~~~~~~~~

.. argparse::
   :module: ert.__main__
   :func: get_ert_parser
   :prog: ert
   :path: workflow
