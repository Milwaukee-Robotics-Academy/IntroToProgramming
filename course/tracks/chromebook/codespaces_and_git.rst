GitHub Codespaces & Git Workflow (Chromebook)
=============================================

GitHub Codespaces gives you the full VS Code editor and integrated terminal inside a Chrome tab—already signed in to your GitHub account with zero local setup.

1. Creating a New Repository
----------------------------

When starting a brand-new 2027 project:

1. Go to `Create a New Repository on GitHub <https://github.com/new>`_.
2. Enter a repository name (for example, ``2027-alpha``) and an optional description.
3. Select **Public** so instructors, mentors, and teammates can review and pull your code onto the team Driver Station laptop.
4. Click **Create repository**.

2. Opening a Repository in GitHub Codespaces
--------------------------------------------

Instead of running ``Git: Clone`` onto your Chromebook's local storage, launch a Codespace directly from GitHub:

1. Open your repository on GitHub (for example, `https://github.com/Milwaukee-Robotics-Academy/2026 <https://github.com/Milwaukee-Robotics-Academy/2026>`_).
2. Click the green **<> Code** button.
3. Select the **Codespaces** tab.
4. Click **Create codespace on <branch>** (or resume an existing Codespace if you already created one for this repo).
5. Wait a moment for browser VS Code to load—your repository is already cloned and authenticated to your GitHub account.

.. tip::

   Because Codespaces authenticates automatically with the GitHub account signed in to Chrome, you do **not** need Windows Credential Manager. Just make sure you are signed into **your** GitHub account in Chrome if sharing a Chromebook.

3. Switching Branches, Committing & Pushing
-------------------------------------------

Always work on your assigned team or personal branch rather than committing directly to ``main``:

1. Click the current branch name in the **bottom-left corner** of VS Code in Chrome and select your team branch (or open the integrated terminal with ``Ctrl + ` `` and run ``git checkout <your-team-number>``).
2. To create a new branch for a lab or feature:

.. code-block:: bash

   git checkout -b 2027-migration

3. After editing and verifying your build, commit and push your work using the **Source Control** sidebar (or terminal):

.. code-block:: bash

   git status
   git add -A
   git commit -m "Describe your change clearly"
   git push -u origin HEAD

4. Stopping Your Codespace When Done
------------------------------------

.. warning::

   **Always stop your Codespace at the end of class!** Leaving Codespaces running uses up your free monthly compute hours.

1. Make sure all your changes are **committed and pushed** to GitHub.
2. Open the Command Palette (``Ctrl + Shift + P``) and run ``Codespaces: Stop Current Codespace``—or go to `https://github.com/codespaces <https://github.com/codespaces>`_, click the ``...`` menu next to your Codespace, and choose **Stop codespace**.
3. You can safely resume the same Codespace next session, or delete old Codespaces once your branches are pushed to GitHub.
