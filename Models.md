# Models
The following is a breakdown of the models used in MyWellnessApp:

* **User**
  * ID (int)
  * Name (string) 
  * Username (string)
  * Password (string)
  * PhysicalActivities (PhysicalActivity)
  * Tasks (Task)
* **PhysicalActivity**
  * ID (int)
  * UserID (int)
  * Repetitions (int)
  * Sets (int)
  * Weight (double)
  * Goal (double)
  * Duration (double)
  * ExcersiseName (string)
  * ExcersiseType (enum)
* **Task**
  * ID (int)
  * UserID (int)
  * Content (string)
  * Date (DateTime)
* **FileIOMessage (enum)**
