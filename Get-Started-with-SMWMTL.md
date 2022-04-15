Thank you for using SMWMTL! This page will help you to get started with the application.

On the above list, you can choose the section you want to use SMWMTL or get help about some features.

|Summary|
|-------|
| 1. [UI overview](#ui-overview)<br>2. [Configure Applications & Other additional features](#configure-applications--other-additional-features)<br>3. [Update SMWMTL](#updating-smwmtl) |

## UI overview

The application UI is intuitive and easy to apprehand, with your applications on the left, applications options and shortcuts on the right and some options for SMWMTL itself on the bottom. This UI is fully configurable and modulable.

<img align="left" src="https://github.com/Kiki79250CoC/SMWMTL/blob/19ceddb716cf35ea6c376e73447e70bad5013b4a/Releases/Images/Wiki/Get%20Started/UI.GetStarted.png" alt="">

### Main window

**1. Applications section** : This section is entierly configurable, and permits you to launch all the applications you wants. Since applications are no longer provided with SMWMTL, you have to provide your own executables.

**2. Sub-menu section** : This section provides options if available (for example to select one of the three possible versions of Lunar Magic) or applications combined in one button on the application section.

**3. Shortcuts** : Those 6 slots can permits you to directly open files you wants from SMWMTL (for example you can open your hack's ROM with Lunar Magic directly from the application).

**4. Settings button** : This button opens applications settings which allows you to access application updates and more.

**5. Bottom bar** : Those buttons permits you to access various extra windows in this application. (1 = Help; 2 = Suggest application; 3 = Report bug/crash; 4 = OS Version; 5 = Task Manager; 6 = About SMWMTL)


***


## Configure Applications & Other additional features

### I. Show or Hide applications buttons you really wants to have

- ***1.*** Click on "Settings".
- ***2.*** On the "Settings" window, go to the "Launcher" tab.
- ***3.*** Select or deselect applications Icons you don't want to see in the main window.
- ***4.*** Once you finished, save your settings.

### II. Configure Lunar Magic slots & Lunar Magic "1 Click to Launch"

#### For enabling a Lunar Magic slot...

- ***1.*** Click on "Settings".
- ***2.*** On the "Settings" window, go to the "Application" tab.
- ***3.*** On the "Application" tab, go to the "Lunar Magic" tab.
- ***4.*** Check on "Enable this slot" to enable it.
- ***5 (Optional).*** If you want to use Header Magic with LM, check on "Enable Header Magic for this slot" to enable it.
- ***6.*** Add a name for your slot (or keep the default one).
- ***7.*** Select the version of the desired Lunar Magic version.
- ***8.*** Click on "Browse..." and go to select your executable.
- ***9.*** Repeat from Step 3 for each slot you wants to enable.
- ***10.*** Once you finished, save your settings.

#### For enabling Lunar Magic "1 Click to Launch"...

- ***1.*** Click on "Settings".
- ***2.*** On the "Settings" window, go to the "Application" tab.
- ***3.*** On the "Application" tab, go to the "Lunar Magic" tab.
- ***4.*** Check on "Enable Lunar Magic '1 Click to Launch'"
- ***5 (Optional).*** If you want to access the sub-menu even with Lunar Magic "1 Click to Launch" enabled, check on "Display version selector on CTRL+Clic [...]".
- ***6.*** Select the slot you want to launch when you click on the Lunar Magic button.
- ***7.*** Once you finished, save your settings.

### III. Configure a SNES Emulator (Snes9x/Bsnes)

- ***1.*** Click on "Settings".
- ***2.*** On the "Settings" window, go to the "Application" tab.
- ***3.*** On the "Application" tab, go to the "Snes9x/Bsnes" tab.
- ***4.*** Select what emulator you want to use (Snes9x, Bsnes or both).
- ***5<sub><sup>.1</sup></sub>.*** For Snes9x :
    - ***5<sub><sup>.1.1</sup></sub>.*** Select the Architecture of Snes9x (x86 or x64).
    - ***5<sub><sup>.1.2</sup></sub>.*** Click "Browse..." and go to select your executable for the selected architecture.
- ***5<sub><sup>.2</sup></sub>.*** For Bsnes :
    - ***5<sub><sup>.2.1</sup></sub>.*** Click "Browse..." and go to select your executable.
- ***6.*** Once you finished, save your settings.

### IV. Configure Smallhacker's Tools applications and sub-menu

#### Show/Hide application buttons on sub-menu

- ***1.*** Click on "Settings".
- ***2.*** On the "Settings" window, go to the "Application" tab.
- ***3.*** On the "Application" tab, go to the "Smallhacker's Tools" tab.
- ***4.*** Select or deselect applications Icons you don't want to see in the main window.
- ***5.*** Once you finished, save your settings.

#### Configure applications

- ***1.*** Click on "Settings".
- ***2.*** On the "Settings" window, go to the "Application" tab.
- ***3.*** On the "Application" tab, go to the "Smallhacker's Tools" tab.
- ***4.*** Click "Browse..." and go to select your executable of the desired application.
- ***5.*** Once you finished, save your settings.

### V. Configure other Applications

- ***1.*** Click on "Settings".
- ***2.*** On the "Settings" window, go to the "Application" tab.
- ***3.*** On the "Application" tab, navigate through the tabs available to found the desired application to configure.
- ***4.*** Click "Browse..." and go to select your executable.
- ***5.*** Once you finished, save your settings.

### VI. Exceptions

- ***AddMusicK :*** Executables for CMD version and GUI version is requested. You can only provide one, but I recommand to put them both.
- ***PIXI:*** Executable of "Configurator" is also requested for access it via SMWMTL. You can not provide it, but I recommand to put them both.
- ***SMWENI and SMWENE :*** Even that those two applications are independant, I recommand to put them both.
- ***PetiteMM and UberASM :*** those two applications are located only from their parent folders


***


## Updating SMWMTL
SMWMTL embed his own update system, which allows to search updates and automatically download and install it (if you enable those options).

In SMWMTL 2.20, this update system (named SMWMTL_Update) is present in his 3rd major version, adding the ability to updating silently your application, and automatically installing the update if you start it manually, instead of just opening the installer and need a human intervention to update the program.

![](https://github.com/Kiki79250CoC/SMWMTL/blob/ba985f7761044526830c7a63d5e986f94369dc8b/Releases/Images/Wiki/Get%20Started/Wiki.SystemUpdatesNotFound.png)

SMWMTL_Update is also intrgrated into the entire application, with an update search mechanism at application startup, an automatic silent application update at startup if an update was previously detected and a update detected notification.