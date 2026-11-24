# Plugin store and updates

Open **Plugins → Store** to install a plugin from the online catalog. Choose **Updates** to see which installed packages have a newer catalog version.

![Example Store listing for Home Assistant with the Install action](images/plugin-store.png)

The screenshot uses Home Assistant as an example package. Available listings come from the live catalog.

1. Search by name, ID, author, description or category. **Sort by** offers **Name (A-Z)**, **Name (Z-A)**, **Updates first** and **Newest version**. For a category view, select a collection in the sidebar.
2. Review the version and compatibility information on the card. Select **Install** to download and verify a compatible package. **Installed** marks a package already at the available version.
3. For a newer release, select **Update** on its card. **Update All** installs all eligible, compatible updates to separately installed packages, including those outside the current search. The result reports any failures.
4. Open the plugin from **Plugin Panels** if it provides a setup screen. To install a package you already have on disk, choose **Add Plugin** and select the `.midimaster` file.

An empty list with a clear search field means there are no listings to display. A catalog connection failure shows a separate error. An incompatible listing shows the reason and disables its install action. App updates are managed under [General](Settings-General).
