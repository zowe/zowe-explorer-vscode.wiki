# Manual Test Cases

## Types of Profiles to test:
- Service Profiles (z/OSMF Profile and FTP Profile)
- Optional Credentials Profiles (z/OSMF Profile without stored Username and Password
- Service Profile with Base Profile
- Inactive Profile 

## Scenarios:
- Test all functionality with Global Validation turned on
- Test all functionality with Global Validation turned off
- Icons should be changed accordingly

## Platform:
- VSCode
- Theia

## OS: 
- Windows
- Ubuntu
- Mac

## Functionalities (Positive and Negative Testing):

### Initialization
- Default Profile loaded in all trees

### Profiles (tested on all trees)
- Create a new profile
- Add an existing profile
- Edit a profile
- Hide a profile
- Delete a profile

### Under Dataset Tree:
  - Filter Datasets
    - Profile is validated (if GV is on)
    - Icon is changed
    - Positive Test: Filtered datasets are added to the tree
    - Negative Test: No Datasets Found is displayed
  - Open a dataset (PDS, Member and PS)
  - Edit a dataset
  - Save a dataset
  - Create a new dataset
  - Rename a dataset (PDS, member and PS)
  - Allocate like
  - Upload a file
  - Copy a dataset
  - Paste a dataset
  - Migrate and Recall a dataset*
  - Icon Test
  - Show Attributes
  - Submit Job
    - Click JobID and Check Jobs Tree for results
  - Issue Command
  