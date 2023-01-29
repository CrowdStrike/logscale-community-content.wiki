:exclamation:You'll need to [fork the logscale-community-content repo](https://github.com/CrowdStrike/logscale-community-content/fork) before proceeding with either of these sections.:exclamation:

# Submitting individual queries, dashboards, alerts, etc

This is done via a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request). The short version:

1. Create or export your dashboard, query, or alert. The file name should reflect the purpose, e.g. `CVE-2011-0762.yaml`. 

2. Add descriptive comments at the top of the file. Comments start with `//`, e.g. `// This is my comment`. 

2. Save the file into the [`Content`](https://github.com/CrowdStrike/logscale-community-content/Content) directory of your forked repo in the appropriate location, e.g. `CrowdStrike/FalconTelemetry/queries`. 

3. All done! Submit the pull request. 

# Creating and submitting packages

Packages are generally considered to be more "complete" in the sense that they generally includes multiple queries, dashboards, etc. The process of creating a package is fairly simple. You'll want to do this from a bash or zsh shell. 

1. Go into the top-level `Packages` directory of the forked repo. Create a directory reflecting the *name* and *product* of the package you're creating. The first directory is the generally the company name, and the subdirectory is generally the product name, e.g. `MyVendor/MyPackage`. Just create a new package directory in the vendor directory if the vendor directory already exists. 

2. Start by [exporting the package](https://library.humio.com/falcon-logscale/packages-create.html#packages-create-export) from LogScale or FLTR. This should generally be exported as an `Application`. Use whatever you'd like for the mandatory fields since we'll replace them later.

3. Save the exported package to the subdirectory you'd created above, e.g. `MyVendor/MyPackage`. 

4. Uncompress the package and delete the zip file, e.g. `unzip MyVendor--MyPackage--0.1.0.zip; rm -f MyVendor--MyPackage--0.1.0.zip`. 

5. Delete the files `README.md` and `manifest.yaml` that were just created, i.e. `rm -f README.md manifest.yaml`. You'll add new ones in the next step. 

6. Save the files [`README.md`](https://raw.githubusercontent.com/CrowdStrike/logscale-community-content/Templates/PackageExport/README.md), [`manifest.yaml`](https://raw.githubusercontent.com/CrowdStrike/logscale-community-content/Templates/PackageExport/manifest.yaml), and [`package-export-build.sh`](https://raw.githubusercontent.com/CrowdStrike/logscale-community-content/Templates/PackageExport/package-export-build.sh) in the subdirectory you'd created. Right-click and "Save As" is the easiest method. 

7. Modify the `README.md` and `manifest.yaml` files as needed. Please be sure to use a text editor, e.g. vim, Visual Studio Code, etc. Office suite applications will likely break the text formatting. 
 
8. Run the command `bash ./package-export-build.sh` from the CLI. This will build the package. 

9. Copy the whole directory and subdirectory you'd created over to your forked repo. It goes in the top-level `Packages` directory of the repo. For example, `cd ../.. ; cp -rf MyVendor/MyPackage CrowdStrike/logscale-community-content/Packages/` from the CLI.

10. All done! Submit the pull request.

# The really, really simple method

[Open an issue](https://github.com/CrowdStrike/logscale-community-content/issues/new) and let us know what you'd like us to add :). We're here to help. 