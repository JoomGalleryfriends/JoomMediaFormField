# JoomMediaFormField
System plugin for Joomla 5/6 and JoomGallery 4: adds a **Choose from JoomGallery** button to the Intro Image and Full Article Image fields of articles (backend and frontend editing).

The button opens the JoomGallery image picker. The chosen image's file path (detail version by default, configurable in the plugin options) is written into the normal Joomla media field, including size info, so the core preview and output keep working. No core files are overridden.

Requirements: JoomGallery 4.x with a local filesystem, and image folders reachable from the web.

## Making a release
1. Write the changes under `Unreleased` in `Changelog.md` (lines starting with `New:`, `Fix:`, `Changed:`, `Removed:`...).
2. GitHub, Actions, **Release**: run it with a version such as `1.0.0`. It sets the version in the manifest, closes the changelog section, builds `plg_system_joommediaformfield_<version>.zip` and publishes a GitHub release.
3. Test the zip. Then run **Offer update to existing installs**: it opens a pull request that adds the version to `updates.xml` and `changelog.xml`. Merging it offers the update to every site.

Build a zip locally: `node tools/release.js build` (writes `dist/`).
