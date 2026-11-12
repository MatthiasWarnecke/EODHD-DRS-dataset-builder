# EODHD-DRS-dataset-builder
The long name of this project is "Building a Dataset for Dynamic-Stock-Recommendation based on EODHD API" The Compustat based dataset for the project “Dynamic-Stock-Recommendation-Machine_Learning-Published-Paper-IEEE” ends 2017-09. This project builds a data set which is starting even before 1990 and is valid up to the latest download date.

## Quickstart
The notebook was developed for windows but should work ander linus as well.

I created a conda environment based on this command:
```shell
conda create -n DRS-dataset-builder python numpy pandas requests ipykernel openpyxl
```

If you would like to use the same packages, use this commad to create the environment from the provided yaml file:
```shell
conda env create --file DRS-dataset-builder.yml
```

The yaml file was created like this:
```shell
conda env export --no-builds > DRS-dataset-builder.yml
```
