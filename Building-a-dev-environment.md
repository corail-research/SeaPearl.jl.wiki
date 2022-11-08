### The happy path
To build a development environment, open a terminal in the root of the project, then follow these steps:
1. `SeaPearl.jl> julia`
2. `julia> ]`
3. `pkg> activate .`
4. `pkg> instantiate`

### Troubleshooting
If something fails, try the following:
1. Check your julia environment (you can see it at the bottom left in VSCode). Is this where you have these packages installed?
2. Check your settings. You might have different versions of julia and maybe you are not using the right one.
3. Delete the manifest.toml file, located at the root of the project and try again.

