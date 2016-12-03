    
# Usage
## Using ATPR with Autopsy

Check https://github.com/KuroAku/atpr/wiki/Autopsy-Integration

## Using ATPR with command line

### Entities extractor:

    mono ATPR.exe -c entities -i <path_to_documents> [-o output_file ]

If `-o` is missing the output will be redirected to STDOUT.

### Dictionary generator:

    mono ATPR.exe -c dictionary -i <path_to_documents> [-o output_file ]

If `-o` is missing the output will be redirected to STDOUT.

### Dictionary matching:

    mono ATPR.exe -c match -i <path_to_documents> -d <path_to_dictionary> [-o output_file]
    
If `-o` is missing the output will be redirected to STDOUT.

### Parse text:

    mono ATPR.exe -c parse -i <path_to_matchfile> [-o output_file]
    
If `-o` is missing the output will be redirected to STDOUT.

## Using ATPR with Docker

Build the image or dowload it from the registry (TODO) and run

    docker run -v <your inputs>:/inputs -v <your dictionaries>:/dictionaries atpr_image atpr <atpr arguments>
    
In this example the input files and the dictionaries are found in `/inputs` and `/dictionaries` respectively inside the docker container. In your atpr command use those directories to found your files.

    docker run -v ~/Desktop/Texts:/inputs atpr_image -v ~/Desktop/Dicts:/dicts \
      atpr -c dictionary -i /inputs -o /dicts/generatedDict.csv
