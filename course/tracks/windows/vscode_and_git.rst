VS Code, GitHub & Git (Windows)
===============================

We use GitHub to store robot code, track changes, and collaborate across teams from WPILib VS Code.

1. Create a GitHub Account & Join MRA
-------------------------------------

1. Open `GitHub <https://github.com/>`_ in a new tab and sign in (or select **Sign up** to create an account).
2. Share your **GitHub username** with your instructor.
3. Accept the email or GitHub banner invitation to join the **Milwaukee Robotics Academy (MRA)** GitHub organization.

2. Switching GitHub Accounts on Shared Windows Laptops
------------------------------------------------------

If you are using a shared lab laptop, another student may already be signed in to GitHub inside VS Code. Before committing or pushing code, verify you are signed in with **your** account:

.. youtube:: pMd6LhfW6Hw

.. tip::

   If Windows keeps signing you in with the wrong GitHub account when pushing code, clear the stored credentials:

   1. Open **Control Panel** -> **User Accounts** -> **Credential Manager** -> **Windows Credentials**.
   2. Remove any saved entries related to ``github.com``.
   3. Sign back in to GitHub from VS Code.

3. Creating a New Repository
----------------------------

When starting a brand-new 2027 project:

1. Go to `Create a New Repository on GitHub <https://github.com/new>`_.
2. Enter a repository name (for example, ``2027-alpha``) and an optional description.
3. Select **Public** so instructors, mentors, and teammates can review and share code.
4. Click **Create repository**.

4. Cloning & Switching Branches Locally
---------------------------------------

To work with an existing repository (such as last season's 2026 codebase):

1. Open WPILib VS Code.
2. Open the Command Palette with ``Ctrl + Shift + P`` (or **View** -> **Command Palette**).
3. Type and select ``Git: Clone``.
4. Paste the repository URL (for example, ``https://github.com/Milwaukee-Robotics-Academy/2026.git``) and choose a local folder.

Alternatively, clone from the integrated terminal:

.. code-block:: bash

   git clone https://github.com/Milwaukee-Robotics-Academy/2026.git

Always work on your assigned team or personal branch rather than committing directly to ``main``:

1. Click the current branch name in the **bottom-left corner** of VS Code and select your branch.
2. Or use the integrated terminal:

.. code-block:: bash

   git checkout <your-team-number>

To create a new branch for a lab or feature:

.. code-block:: bash

   git checkout -b 2027-migration
