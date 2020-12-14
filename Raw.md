# Overview

scWGS produces fastqs, per cell metadata, and in the case of DLP, images.  Standardization of the results output by scWGS experiments will allow for interoperation of pipelines, data management solutions, and software implementations.

Two formats are described below, a format for FASTQ datasets post demultiplexing and a format for DLP nozzle images.

# General Specification

A conforming dataset has the following structure:

- a set of files in a directory
- a `metadata.yaml` file at the root of the directory containing the files

The `metadata.yaml` file has the following structure at a minimum:

- A files section containing a list of files and file associated metadata
- A meta section containing a list of additional metadata for the dataset

The files section has filenames as keys, and as values a dictionary of metadata for that file.

The meta section is freeform but must have a type and a version.  For example:

```
files:
  file1.txt:
    metadata1: value1
    metadata2: value2
  subdir/file2.txt:
    metadata1: value3   
meta:
  type: dlpfastqs
  version: v0.1.2
```

All filenames specified in the filenames section are relative to the root directory containing the metadata.yaml file. No files should be added that are outside the root directory and .. is not permitted in any of the filenames.

The meta section may also contain identifiers, lists of identifiers, or dictionaries of metadata as required for interpretation of the data. Eg:

```
meta:
  ...
  library_id: A1235
  sample_ids:
    - SA123
    - SA456
```

The `metadata.yaml` file should not be included in the list of files in the metadata file itself.

# Cell FASTQ Specification

The cell fastq format consists of a set of cell / lane specific fastq files and a `metadata.yaml` file.

## Metadata file

### Files section

The entry for each fastq file requires the following metadata:

- cell_id: ID of the cell, no set format (string)
- read_end: paired read end 1 or 2 (integer)
- flowcell_id: ID of the flowcell (string)
- lane_number: lane number within the flowcell (string)

See the following example:

```
files:
  SA039_A108851A_TAGGAT-AATTAT_1.fastq.gz:
    cell_id: SA039-A108851A-R29-C05
    flowcell_id: H7FMYCCX2
    lane_number: '7'
    read_end: 1
  SA039_A108851A_TAGGAT-AATTAT_2.fastq.gz:
    cell_id: SA039-A108851A-R29-C05
    flowcell_id: H7FMYCCX2
    lane_number: '7'
    read_end: 2
  ...
```

### Meta section

The meta section contains the fields:

- type: should be dlpfastqs
- version: version of the data (string)
- library_id: ID of the library (string)
- sample_ids: list of sample ids in the dataset (list of string)

In addition, the following sections are required:

- cells
- lanes

### Cells subsection

The cells section contains additional metadata per cell.  The following fields are suggested per cell:

- column: column in the chip (integer)
- condition: experimental condition for this region of the chip (string)
- img_col: column in the chip when the chip is flipped upside down for fluorescent imaging (integer)
- index_i5: name of the i5 barcode (string)
- index_i7: name of the i7 barcode (string)
- index_sequence: primer_i7-primer_i5 (string)
- cell_call: estimated cell state dead, live, dividing, doublet etc (string)
- primer_i5: sequence of the i5 barcode (string)
- primer_i7: sequence of the i7 barcode (string)
- row: integer, row in the nanowell array
- sample_id: ID of the sample for this region of the chip (string) 
- sample_type: type of sample for this region of the chip (string)
- is_control: contains a control cell vs a cell from the sample of interest (boolean)

An example is given below:

```
meta:
  cells:
      SA1255LA-A108851A-R30-C68:
      column: 68
      condition: A
      img_col: 5
      index_i5: i5-30
      index_i7: i7-68
      index_sequence: GTATAG-CCGGTG
      library_id: A108851A
      pick_met: C1
      primer_i5: CCGGTG
      primer_i7: GTATAG
      row: 30
      sample_id: SA1255LA
      sample_type: P
      is_control: true
    SA1255LA-A108851A-R30-C70:
      column: 70
      condition: A
      img_col: 3
      index_i5: i5-30
      index_i7: i7-70
      index_sequence: GCTGTA-CCGGTG
      library_id: A108851A
      pick_met: C1
      primer_i5: CCGGTG
      primer_i7: GCTGTA
      row: 30
      sample_id: SA1255LA
      sample_type: P
      is_control: true
    ...
```

### Lanes subsection

- read_type: sequencing read type, usually P for paired (string)
- sequencing_centre: name of the sequencing center (string)
- sequencing_instrument: type of sequencing instrument (string)
- sequencing_library_id: ID of the library as given by the sequencing center (string)

An example is given below:

```
meta:
  lanes:
    H7FMYCCX2:
      '7':
        read_type: P
        sequencing_centre: GSC
        sequencing_instrument: HiSeqX
        sequencing_library_id: PX1600
    ...
```

# Nozzle Image Specification

The nozzle image format consists of a set of png files, a `catalog.csv`, and a `metadata.yaml` file.  Nozzle image datasets are library specific.

## Image files

Two types of image files are included, well images and background images.  Image files follow the filename format `{library_id}_R{row}_C{column}.png` for a well with the given row and column with library id `library_id`.  Background images follow the filename format `background_{n}.png` for the nth background image.

## Catalog file

The catalog file is a comma delimited file with the following columns:

| Column                        | Description                                                   |
|-------------------------------|---------------------------------------------------------------|
| DropNo                        | Incrementing integer assigned to each drop                    |
| X                             | X position of the detected object / cell                      |
| Y                             | Y position of the detected object / cell                      |
| Diameter                      | Diameter of the detected object / cell                        |
| Elongation                    | Elongation of the detected object / cell                      |
| Circularity                   | Circularity of the detected object / cell                     |
| Intensity                     | Intensity of the detected object / cell                       |
| Plate                         | Plate value from Cellenone                                    |
| Well                          | Well value from Cellenone                                     |
| Target                        | Target value from Cellenone                                   |
| Field                         | Field value from Cellenone                                    |
| XPos                          | X Position in the chip, equivalent to column                  |
| YPos                          | Y Position in the chip, equivalent to row                     |
| Date                          | Date on which the spot was dispensed                          |
| Time                          | Time at which the spot was dispensed                          |
| ImageFile                     | Hyperlink format filename of the nozzle image                 |
| original_filename             | Original filename of the nozzle image                         |
| chip_row                      | Row on the chip                                               |
| chip_column                   | Column on the chip                                            |
| original_background_filename  | Original filename of the background image                     |
| original_background_extension | Original filename extension of the background image           |
| ejection_zone_boundary        | Ejection zone boundary setting for this spotting event        |
| sedimentation_zone_boundary   | Sedimentation zone boundary setting for this spotting event   |
| library_id                    | Library ID                                                    |
| filename                      | Filename of the image in this dataset                         |
| background_filename           | Filename of the background image in this dataset              |
| background_idx                | Incrementing integer index of the background image            |

## Metadata file

The metadata file contains two top level sections, filenames and meta.

### Filenames section 

The filenames section contains a list paths of cell images, background images, and the `catalog.csv` path.

### Meta section

The meta section contains the fields:

- library_id: the library ID

Additionally, the meta section contains the following subsections:

- background: background images with the following subsections:
  - instances: a list of background image instances with field idx for the index of the instance 
  - template: a filename template that can be interpreted with instances, set to `background_{idx}{extension}`. 

- cell_images:
  - instances: a list of image instances with fields row, column, `library_id` for the metadata of each image instance 
  - template: a filename template that can be interpreted with instances, set to `'{library_id}_R{row:02d}_C{column:02d}.png'`

Example:

```
meta:
  background:
    instances:
    - idx: 0
    - idx: 1
    template: background_{idx}{extension}
  cell_images:
    instances:
    - column: 7
      library_id: A108740A
      row: 11
    - column: 8
      library_id: A108740A
      row: 11
    - column: 9
    template: '{library_id}_R{row:02d}_C{column:02d}.png'
  library_id: A108740A
```

