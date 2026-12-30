# 2. Installing Native Gantt

## 2.1 Installation order

Native Gantt is one paid engine plus several free adapter modules. Install in this order:

1. **`web_gantt_native`** — the Gantt engine (paid). Install this first.
2. **One adapter** for the Odoo app you want Gantt for:
    - `project_native` for Odoo Project,
    - `mrp_gantt_native` for Manufacturing,
    - `hr_holidays_gantt_native` for HR Leave.
3. **Optional Project add-ons** — if you installed `project_native`:
    - `project_native_exchange` for saving project plans to XML or Excel and loading them back,
    - `project_native_report_advance` for PDF reports of the Gantt.

Widget dependencies (`web_widget_colorpicker`, `web_widget_time_delta`) are pulled in automatically by Odoo when you install an adapter. You do not install them by hand.

!!! tip "Install only what you need"
    You don't have to install all adapters. Start with `web_gantt_native + project_native`. Add MRP, Leave, Exchange, or PDF later when you need them.

## 2.2 Enterprise Edition

1. Purchase `web_gantt_native` through the [Odoo App Store](https://apps.odoo.com/apps/modules/browse?author=Viktor+Vorobjov), using the same account your Odoo instance is registered with.

    ![Odoo App Store author page filtered to Viktor Vorobjov, listing Native Gantt modules](images/02_app_store_author.png)

2. In Odoo, log in as administrator and activate **Developer Mode**: Settings → General Settings → scroll to bottom → click **Activate Developer Mode**.
3. Open the **Apps** menu. At the top, click **Update Apps List**, then confirm.

    ![Apps menu top bar in Developer Mode — the Update Apps List link (highlighted) refreshes the module list](images/02_apps_update_list.png)

4. Search for **Gantt Native** and click **Install** on `web_gantt_native`.

    ![Apps page filtered by "gantt native" — click any module's Activate button (highlighted) to install it](images/02_apps_search_install.png)

5. Search for the adapter you need (e.g. `project_native`) and click **Install**. Odoo will install the widget dependencies automatically.
6. Repeat step 5 for any other adapters you want.

## 2.3 Community Edition

1. Purchase `web_gantt_native` on the [Odoo App Store](https://apps.odoo.com/apps/modules/browse?author=Viktor+Vorobjov).
2. On the Odoo App Store, go to **My Account → Sale Orders → SOxxxx/xxxxxxx** for the purchase. Click **Download** under the order — pick the matching Odoo version. You'll get a zip.
3. Repeat for any free adapters you want from the same author page (`project_native`, `mrp_gantt_native`, `hr_holidays_gantt_native`, `project_native_exchange`, `project_native_report_advance`). Each one is its own zip.
4. Extract every zip into your Odoo `addons` folder (or any path listed in `addons_path` of your config).
5. Restart your Odoo server.
6. Log in as administrator, activate **Developer Mode**, open the **Apps** menu, click **Update Apps List**.
7. Install the modules in the order from [§2.1](#21-installation-order) — engine first, then adapter(s).

## 2.4 Odoo.sh

1. Purchase `web_gantt_native` on the [Odoo App Store](https://apps.odoo.com/apps/modules/browse?author=Viktor+Vorobjov).
2. Download the zip from **My Account → Sale Orders** (same as Community). Repeat for any free adapters.
3. In your Odoo.sh project's git repository, place each module in a folder that Odoo.sh scans for custom modules (typically the project root or a custom-addons subfolder — see your project's structure).
4. Commit and push to your development or staging branch.
5. Odoo.sh rebuilds the branch automatically. Once green, log in and install the modules from the **Apps** menu in the order from [§2.1](#21-installation-order).

## 2.5 Verifying the installation

After installing, you should see a **Gantt** view button in the relevant Odoo app:

- After `project_native` — open **Project** → any project → top-right view switcher includes a Gantt icon.
- After `mrp_gantt_native` — open **Manufacturing** → Manufacturing Orders → Gantt view in the view switcher.
- After `hr_holidays_gantt_native` — open **Time Off** → leave requests → Gantt view in the view switcher.

![Project tasks page view switcher with the Native Gantt button (last) highlighted](images/02_view_switcher.png)

If the Gantt button does not appear, check:

- **Apps List was updated** after dropping the modules in (Community / Odoo.sh).
- **`web_gantt_native` is installed and active** (Apps → search → state should be Installed).
- **Browser cache** — hard-reload (Ctrl-F5 / Cmd-Shift-R).

## 2.6 Rights to save and to load a project

`project_native_exchange` adds two rights, **Allow Save** (save a project to an XML or Excel file) and **Allow Load** (load a project from an XML file, or the changes of a plan from an Excel file). The *Exchange* menu under *Project* is shown to users with either right, and each entry only to users who have its right. Without the right, saving or loading is refused. Give the rights on the *Access Rights* tab of the user form; developer mode is not needed. On Odoo 18 each right is its own drop-down; on Odoo 19 and 20 one *Exchange* drop-down offers *Allow Save*, *Allow Load* or *Both (Save + Load)*. Loading XML creates a project, so it also needs the *Administrator* role of the Project app; loading Excel does not. How to save and load is described in [chapter 10](10_exchange.md).

## 2.7 Uninstalling

Uninstall a Native module from the **Apps** menu like any other. The Odoo pages it added the Gantt to stay open and get back the views Odoo declares for them, in Odoo's own order; the view you land on is the one you had before Native. An action whose list of views you changed yourself only loses the Gantt.

![The Tasks page of a project after Native is uninstalled: the views of Odoo in the switcher and no Gantt button](images/02_after_uninstall.png)

A Gantt view you made yourself is not deleted. While `web_gantt_native` is installed it keeps working, even when you remove a module such as `project_native`, as long as the view uses no field of that module. When `web_gantt_native` itself goes, nothing can draw the view, so the Gantt leaves the pages that used it and they open with their other views. Install `web_gantt_native` again and the view works again; add `ganttaps` back to the list of views of your page yourself, because that list is not restored.

Removing a module also removes the modules that depend on it. On Odoo 19 and 20 `mrp_gantt_native` depends on `project_native`, so uninstalling `project_native` takes the Manufacturing Gantt away too.

!!! warning "You uninstalled a Native module earlier and a page no longer opens"
    Earlier releases could leave the Gantt among the views of a page after the module was gone. Such a page answers *Oops! Something went wrong*, with *No default view of type 'ganttaps' could be found!* in the technical details. Install the current release of `web_gantt_native` from the **Apps** menu and uninstall it again: the Gantt is taken out of every page, your own ones included, and the pages open.
