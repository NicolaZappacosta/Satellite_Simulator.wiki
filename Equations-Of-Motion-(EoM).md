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
### `__updateHISTORY()` - Private
This is a private method which takes as input the current instantaneous state and updates the `HISTORY` of the class. 
This method happens a new `HISTORY` to the `self.HISTORY` attribute. If the attribute `self.HISTORY` is not present it is initialized.
### Update 