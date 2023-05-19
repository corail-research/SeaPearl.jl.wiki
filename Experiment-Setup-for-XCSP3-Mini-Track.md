## Getting the Competition Instances

This script can be used to download and extract the instances for the mini track of the XCSP3 competition.

```
#!/bin/bash

wget https://www.cril.univ-artois.fr/~lecoutre/compets/instancesXCSP22.zip
unzip instancesXCSP22.zip 
rm -rf instancesXCSP22.zip
rm -rf instancesXCSP22/COP
rm -rf instancesXCSP22/CSP
cd instancesXCSP22
cd MiniCOP
for lzma_file in *.lzma; do xz --decompress "$lzma_file"; done
cd ../MiniCSP
for lzma_file in *.lzma; do xz --decompress "$lzma_file"; done
cd ../../
```
## Setting up the env

1. Connect to the host
2. Load the julia module: `module load julia` - On the CIRRELT machines, this should load julia 1.7.2
3. Git pull SeaPearl and complete the setup with the following bash script:

```
#!/bin/bash
git clone https://github.com/corail-research/SeaPearl.jl.git

# Check if Julia is already installed
if ! command -v julia &> /dev/null
then
    echo "Julia could not be found. Installing..."
    wget https://julialang-s3.julialang.org/bin/linux/x64/1.7/julia-1.7.0-linux-x86_64.tar.gz
    tar -xvzf julia-1.7.0-linux-x86_64.tar.gz
    sudo mv julia-1.7.0 /opt/
    sudo ln -s /opt/julia-1.7.0/bin/julia /usr/local/bin/julia
    echo "Julia 1.7.0 has been installed"
else
    echo "Julia is already installed"
fi

cd SeaPearl.jl

# Activate the project and add the packages
julia --eval 'using Pkg; Pkg.activate("."); Pkg.instantiate(); Pkg.precompile()'
```
4. At this point, the setup should be complete. You can now evaluate the solver on the instances. You should be able to iterate over the XCSP3 instances using this bash script:
```
#!/bin/bash

# Directory containing the XML files
directory="instancesXCSP22"

# Find all XML files recursively in the directory
xml_files=$(find "$directory" -type f -name "*.xml")
# Keep track of the count per prefix
declare -A prefix_count

# Iterate over each XML file
for xml_file in $xml_files; do
    # Extract the prefix from the file name
    prefix=$(basename "$xml_file" | awk -F "-" '{print $1}')
    
    # Check if the prefix count exceeds three
    if [[ ${prefix_count[$prefix]} -lt 3 ]]; then
        # Process the XML file (replace with your desired command)
        echo "Processing $xml_file"

        # Add your command to process the XML file here
        # Process the XML file with Julia
        echo "Processing $xml_file"
    
        # Run the Julia file and handle any errors
        julia my_script.jl "$xml_file"
        exit_code=$?
    
        if [ $exit_code -ne 0 ]; then
            echo "Julia script encountered an error for $xml_file (Exit code: $exit_code)"
        fi

        # Increment the prefix count
        prefix_count[$prefix]=$(( ${prefix_count[$prefix]} + 1 ))
    fi    
done
```

