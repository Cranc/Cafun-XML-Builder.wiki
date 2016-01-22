# Adding Cells
By clicking on the Add Cell button a new window will open where you can enter information about the Cell

![Clicking on the Add Cell button will open a new window](http://s8.postimg.org/uq60w6lsl/Main_Form.jpg)

here you enter the Information about the cell you want to create
* Name: defines the cell-type
* Color: each field represents one part of the RGB Color code, currently only decimal values from 0-255 are allowed.
* Add cell to chart: if this box is checked the Cell will end up in the chart of Cafun.

![Cell Form ](http://s15.postimg.org/sey1k1ugb/Cell_Form.jpg)

# Adding a Mutation
Before adding a Mutation a Cell needs to exist and to be selected (by clicking on the cell in the list).

![creating a mutation](http://s21.postimg.org/hfhxnd8c7/Main_Form.jpg)

Now the clicking the Add Mutation Button will open another window to enter information
* Name: optional will not end up in the .Xml, the name will be displayed in the list.
* Cell-type: defines to which cell-type the Cell will mutate
* probability: defines the chance of the mutation (example valid: 0.3 invalid: 0,3)
* priority: defines the priority of the mutation. (priority from left to right: **top | very-high | high | medium | default | low | very-low | lowest**)

![MutationForm](http://s27.postimg.org/3u1j0e1o3/Mutation_Form.jpg)

# Adding a Condition
Before adding a Condition a Cell and a Mutation need to be selected (by clicking on the cell and then on the mutation).

![Form](http://s11.postimg.org/q4t73vxqb/Main_Form.jpg)

Now the click on Add condition Button will open a window with the specific information of the condition
* cell-type: defines the cell-type which the conditions need to meet.
* min: optional value that defines the minimum of the cell-types occurrences to meet criteria.
* max: optional value that defines the maximum of the cell-type occurrences to meet criteria.
* scope: optional value that defines the directions of cells that need to meet the criteria (you can choose multiple).
![Condition Form](http://s11.postimg.org/c11x98fwj/Condition_FOrm.jpg)

# Writing the Xml
When finished you can write the Xml with a click on the Write Button

![MainForm Write](http://s14.postimg.org/dsyxsy7ip/Main_Form.jpg)

A window will open where you can enter main information about this Xml file
* name: defines the name of the file it is saved as and the name of the Cafun simulation.
* author: defines the name of the author who created this file.
* guide: a field to describe how to use the simulation.
* description: a field to describe what the simulation does.

![Write Form](http://s10.postimg.org/ulp8dany1/write.jpg)

After hitting Write the Window will close and the file will be saved in a special folder located in the same directory where the .exe is located (the directory will be created if it does not exist)
![](http://s7.postimg.org/va0zxhvwb/file.jpg)

The folder now includes our created Cafun ready Xml file:
![](http://s7.postimg.org/9js607ruj/mycafun.jpg)

# Deleting
Deleting a Mutation,Cell or Condition is simply done by clicking on said Mutation,Cell or Condition and clicking the Delete Button under the list containing the item. 
**Be careful deleting a Cell means deleting all of its mutations and conditions!**

# Changing
Changing a Mutation,Cell or Condition follows the same steps as Deleting one, but instead it will open the representative window to change information of said object. 