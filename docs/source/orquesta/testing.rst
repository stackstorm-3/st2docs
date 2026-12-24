Workflow Testing
================

You can write and run offline unit tests for Orquesta workflow definitions using the
``orquesta-rehearse`` command-line utility included with Orquesta. ``orquesta-rehearse`` inspects
your workflow definition and simulates its execution using mocked task results and statuses,
without requiring a running |st2| environment, MongoDB, or RabbitMQ.

This makes it possible to validate branching logic, YAQL/Jinja expressions, context propagation,
``with: items`` iterations, error handling, retries, and workflow outputs locally or in CI.

Prerequisites
-------------

``orquesta-rehearse`` is installed as part of the ``orquesta`` Python package:

* On a packaged |st2| installation, it is located inside the |st2| virtual environment
  (typically ``/opt/stackstorm/st2/bin/orquesta-rehearse``).
* In a development or CI environment where ``orquesta`` is installed in an active virtual
  environment, ``orquesta-rehearse`` is available directly on your ``PATH``.

Command-Line Usage
------------------

Run a single workflow test spec:

.. code-block:: bash

    orquesta-rehearse -p <base-path> -f <test-spec-path>

Run all workflow test specs in a directory:

.. code-block:: bash

    orquesta-rehearse -p <base-path> -d <test-spec-dir>

CLI Options
~~~~~~~~~~~

+--------------------------+----------+----------------------------------------------------------+
| Option                   | Required | Description                                              |
+==========================+==========+==========================================================+
| ``-p``, ``--base-path``  | Yes      | Base directory where workflow definitions, test specs,   |
|                          |          | and fixture files are located.                           |
+--------------------------+----------+----------------------------------------------------------+
| ``-f``, ``--test-spec``  | No*      | Path to a single YAML test spec file, relative to        |
|                          |          | ``--base-path``.                                         |
+--------------------------+----------+----------------------------------------------------------+
| ``-d``,                  | No*      | Path to a directory containing YAML test spec files,     |
| ``--test-spec-dir``      |          | relative to ``--base-path``. Runs every file in the      |
|                          |          | directory.                                               |
+--------------------------+----------+----------------------------------------------------------+
| ``--debug``              | No       | Enable ``DEBUG`` logging to inspect step-by-step task    |
|                          |          | state transitions and assertion comparisons.             |
+--------------------------+----------+----------------------------------------------------------+

.. note::
   \* Exactly one of ``-f`` / ``--test-spec`` or ``-d`` / ``--test-spec-dir`` must be provided.
   ``orquesta-rehearse`` exits with status ``0`` when all tests pass and ``1`` if any test fails.

Test Spec Reference
-------------------

A rehearsal test spec is a YAML file describing the workflow under test, optional inputs and
context, mocked task execution results, and expected assertions.

Top-Level Properties
~~~~~~~~~~~~~~~~~~~~

+--------------------------------+----------+----------------------------------------------------+
| Property                       | Required | Description                                        |
+================================+==========+====================================================+
| ``workflow``                   | Yes*     | Path to the Orquesta workflow definition YAML file |
|                                |          | (relative to ``--base-path``, or absolute).        |
+--------------------------------+----------+----------------------------------------------------+
| ``expected_task_sequence``     | Yes      | Ordered list of task IDs expected to execute.      |
|                                |          | Implicit engine transitions such as ``continue``   |
|                                |          | appear in the sequence when reached. Tasks on      |
|                                |          | non-zero routes use ``<task_id>__r<route>``        |
|                                |          | (for example, ``task4__r1``).                      |
+--------------------------------+----------+----------------------------------------------------+
| ``inputs``                     | No       | Dictionary of workflow input values. Defaults to   |
|                                |          | ``{}``.                                            |
+--------------------------------+----------+----------------------------------------------------+
| ``context``                    | No       | Dictionary of external/runtime context injected    |
|                                |          | into workflow inspection and execution (for        |
|                                |          | example, ``st2`` attributes accessed via           |
|                                |          | ``ctx().st2``). Defaults to ``{}``.                |
+--------------------------------+----------+----------------------------------------------------+
| ``mock_action_executions``     | No       | List of mocked task execution entries. Tasks not   |
|                                |          | listed default to ``succeeded`` with ``null``      |
|                                |          | result. Defaults to ``[]``.                        |
+--------------------------------+----------+----------------------------------------------------+
| ``expected_workflow_status``   | No       | Expected final workflow status (for example,       |
|                                |          | ``succeeded``, ``failed``, ``canceled``). Defaults |
|                                |          | to ``succeeded``.                                  |
+--------------------------------+----------+----------------------------------------------------+
| ``expected_output``            | No       | Expected workflow ``output`` dictionary.           |
+--------------------------------+----------+----------------------------------------------------+
| ``expected_routes``            | No       | Expected workflow execution routes list. Defaults  |
|                                |          | to ``[[]]``.                                       |
+--------------------------------+----------+----------------------------------------------------+
| ``expected_term_tasks``        | No       | List of expected terminal task IDs (using          |
|                                |          | ``<task_id>__r<route>`` for non-zero routes).      |
+--------------------------------+----------+----------------------------------------------------+
| ``expected_errors``            | No       | List of expected runtime error objects             |
|                                |          | (``type``, ``message``, and optional ``task_id``,  |
|                                |          | ``route``, ``task_transition_id``, ``result``,     |
|                                |          | ``data``).                                         |
+--------------------------------+----------+----------------------------------------------------+
| ``expected_inspection_errors`` | No       | Dictionary of expected spec inspection errors      |
|                                |          | keyed by ``syntax``, ``semantics``,                |
|                                |          | ``expressions``, ``context``, and ``contents``.    |
|                                |          | When non-empty, workflow execution is skipped      |
|                                |          | after asserting inspection errors.                 |
+--------------------------------+----------+----------------------------------------------------+

.. note::
   \* For testing workflow reruns instead of starting from a workflow definition, replace
   ``workflow`` with ``workflow_state`` (a serialized ``WorkflowConductor`` state object) and
   ``rerun_tasks`` (a list of ``task_id`` / optional ``route`` and ``reset_items`` entries).

Mock Action Execution Properties
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Each item in ``mock_action_executions`` supports the following fields:

+-----------------+----------+-----------------------------------------------------------------+
| Property        | Required | Description                                                     |
+=================+==========+=================================================================+
| ``task_id``     | Yes      | Name of the task in the workflow definition.                    |
+-----------------+----------+-----------------------------------------------------------------+
| ``status``      | No       | Mocked execution status (for example, ``succeeded`` or          |
|                 |          | ``failed``). Defaults to ``succeeded``.                         |
+-----------------+----------+-----------------------------------------------------------------+
| ``result``      | No       | Inline result value returned by the mocked action (string,      |
|                 |          | number, boolean, list, dict, or ``null``).                      |
+-----------------+----------+-----------------------------------------------------------------+
| ``result_path`` | No       | Path to a fixture file containing the mock result (relative to  |
|                 |          | ``--base-path``, or absolute). Files ending in ``.json``,       |
|                 |          | ``.yaml``, or ``.yml`` are parsed automatically; other files    |
|                 |          | are read as raw text.                                           |
+-----------------+----------+-----------------------------------------------------------------+
| ``item_id``     | No*      | Zero-based item index. Required when mocking a ``with: items``  |
|                 |          | task.                                                           |
+-----------------+----------+-----------------------------------------------------------------+
| ``seq_id``      | No       | Specific execution sequence index to match when the same task   |
|                 |          | runs multiple times.                                            |
+-----------------+----------+-----------------------------------------------------------------+
| ``route``       | No       | Route index associated with the task. Defaults to ``0``.        |
+-----------------+----------+-----------------------------------------------------------------+
| ``iter_id``     | No       | Starting iteration offset for matching repeated task runs.      |
|                 |          | Defaults to ``0``.                                              |
+-----------------+----------+-----------------------------------------------------------------+
| ``num_iter``    | No       | Number of consecutive task runs this mock entry applies to      |
|                 |          | (useful for testing task retries). Defaults to ``1``.           |
+-----------------+----------+-----------------------------------------------------------------+

Examples
--------

Basic Sequential Workflow
~~~~~~~~~~~~~~~~~~~~~~~~~

Suppose your pack or project directory has the following layout:

.. code-block:: text

    my_pack/
    ├── actions/
    │   └── workflows/
    │       └── sequential.yaml
    └── tests/
        └── workflows/
            └── test_sequential.yaml

Given ``actions/workflows/sequential.yaml``:

.. code-block:: yaml

    version: 1.0

    description: A basic sequential workflow.

    input:
      - name

    vars:
      - greeting: null

    output:
      - greeting: <% ctx().greeting %>

    tasks:
      task1:
        action: core.echo message=<% ctx().name %>
        next:
          - when: <% succeeded() %>
            publish: greeting=<% result() %>
            do: task2
      task2:
        action: core.echo
        input:
          message: "All your base are belong to us!"
        next:
          - when: <% succeeded() %>
            publish:
              - greeting: <% ctx("greeting") %>, <% result() %>
            do:
              - task3
      task3:
        action: core.echo message=<% ctx('greeting') %>
        next:
          - when: <% succeeded() %>
            publish: greeting=<% result() %>

Create ``tests/workflows/test_sequential.yaml``:

.. code-block:: yaml

    ---
    workflow: actions/workflows/sequential.yaml
    inputs:
      name: Stanley
    expected_task_sequence:
      - task1
      - task2
      - task3
      - continue
    mock_action_executions:
      - task_id: task1
        result: Stanley
      - task_id: task2
        result: All your base are belong to us!
      - task_id: task3
        result: Stanley, All your base are belong to us!
    expected_output:
      greeting: Stanley, All your base are belong to us!

Run the test from the directory containing ``my_pack``:

.. code-block:: bash

    orquesta-rehearse -p my_pack -f tests/workflows/test_sequential.yaml

Passing Runtime ``context`` (e.g. ``ctx().st2``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If a workflow reads attributes from ``ctx().st2`` (see :doc:`StackStorm Runtime <stackstorm>`),
provide them under ``context`` in the test spec so both inspection and execution succeed offline:

.. code-block:: yaml

    ---
    workflow: actions/workflows/sequential_w_context.yaml
    inputs:
      name: Stanley
    context:
      st2:
        api_url: http://localhost
        user: stanley
        pack: my_pack
    expected_task_sequence:
      - task1
      - task2
      - task3
      - continue
    mock_action_executions:
      - task_id: task1
        result: Stanley
      - task_id: task2
        result: All your base are belong to us!
      - task_id: task3
        result: Stanley, All your base are belong to us!
    expected_output:
      greeting: Stanley, All your base are belong to us!
      api_url: http://localhost

Testing Failures, Fixtures, Retries, and ``with: items``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can simulate task failures, load large mock payloads from files, test retry loops, and mock
individual ``with: items`` executions:

.. code-block:: yaml

    # Simulate a failed task and assert failed workflow status
    ---
    workflow: actions/workflows/error_handling.yaml
    expected_task_sequence:
      - task1
      - log_error
      - fail
    mock_action_executions:
      - task_id: task1
        status: failed
        result_path: tests/fixtures/task1_error.json
      - task_id: log_error
        result: logged
    expected_workflow_status: failed

.. code-block:: yaml

    # Mock individual items in a with: items task
    ---
    workflow: actions/workflows/process_items.yaml
    expected_task_sequence:
      - process_item
      - summarize
    mock_action_executions:
      - task_id: process_item
        item_id: 0
        result: fee
      - task_id: process_item
        item_id: 1
        result: fi
      - task_id: process_item
        item_id: 2
        status: failed
        result: null
    expected_output:
      items:
        - fee
        - fi
        - null

.. code-block:: yaml

    # Fail the first 2 attempts of task1 (for retry testing), then let attempt 3 default to succeeded
    ---
    workflow: actions/workflows/retry_example.yaml
    expected_task_sequence:
      - init
      - task1
      - task1
      - task1
      - task2
    mock_action_executions:
      - task_id: task1
        num_iter: 2
        status: failed

Running a Directory of Workflow Tests
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To run all test specs in ``tests/workflows`` at once (for example, in pack CI alongside
``st2-run-pack-tests``):

.. code-block:: bash

    orquesta-rehearse -p my_pack -d tests/workflows --debug

.. note::
   ``orquesta-rehearse -d`` runs every file directly inside the specified directory. Keep helper
   fixture files (such as ``result_path`` JSON/YAML payloads) in a separate directory such as
   ``tests/fixtures/`` rather than inside ``tests/workflows/``.
