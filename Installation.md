# Manual installation

Download the ZIP file of the latest release, unzip, `chmod` and run it:

https://github.com/MaxAtoms/RepoStatusTable/releases

# As .NET Global Tool

First you will need to create a personal access token and add the NuGet feed (more information in the [official documentation](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-nuget-registry#authenticating-to-github-packages)):

`dotnet nuget add source --username USERNAME --password TOKEN --store-password-in-clear-text --name MaxAtomsNuGet "https://nuget.pkg.github.com/MaxAtoms/index.js`

Add RepoStatusTable as global .NET tool:

`dotnet tool install --global repostatustable`
