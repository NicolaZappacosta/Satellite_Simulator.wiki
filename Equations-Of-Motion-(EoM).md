Despite the name, `EoM()` is a class intended to store the attitude and positional values of the body. This is a support class.
The EoM stores the following data as attributes:
1. `Object_date`: date of creation of the object. At the moment this information is not used.
2. `ID`: ID of the EoM, used to differentiate multiple instances of the same class.
3. `r`: Instantaneous Position values. It is stored as a NumPy array. 
4. `v`: Instantaneous Velocity values. It is stored as a NumPy array.
5. `q`: Instantaneous Quaternion values. It is stored as a NumPy array.
6. `w`: Instantaneous Angular rate values. It is stored as a NumPy array.
7. `t`: Instantaneous Time value. It is stored as a float.
8. `HISTORY`: History of the state of the EoM. It is stored as a pandas frame.

## Methods
### `__init__()` - Constructor
The contractor initialises the state, history and ID of the class.
### `__updateHISTORY()` - Private
This private method takes the current instantaneous state as input and updates the `self.HISTORY` of the attribute. If the attribute `self.HISTORY` is not present it is initialized.
### `updateEoM()` - Public
This method takes as input array of the state, stores the last elements as instantaneous state and appends the history.
### `appendHISTORY()` - Public
This method takes as input a compatible history, stores the last element as the instantaneous state and appends the history.
*TODOs*: It should be checked the History consistency every time something is appended(e.g. time consistency etc.)
### `printHISTORY()` - Public
This method prints the history.
*TODOs*: It can be extended and adapted to the printing options of pandas.
### `getHISTORY()` - Public
Interface method to get the `self.HISTORY` attribute.
*TODOs*: to be debated if `HISTORY` should be a private attribute.
### `saveHISTORY()` - Public
This method saves the history in a given folder.
- Inputs:
   - *path*: path of the folder in which the history needs to be saved.
The file is saved with the class ID as .csv file. \
*TODOs*:
- EXTERNALIZE THE INPUT FOR THE SAVING DIRECTORY.
- DATAHANDLING TO BE IMPROVED. THE DATA FROM THE OBJECT CAN BE DISCHARGED AND APPENDED.
- LOADING HISTORY

### `eom2HISTORY()` - Static
Static method to refactor the EoM data into `HISTORY` format.