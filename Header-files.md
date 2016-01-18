# .hpp vs .h/.cpp

.hpp files must only be used for template. .h/.cpp file must be preferred whenever possible.
All code have to be in the cpp file, except accessors, which are allowed in the class declaration (.h) if basic (like just a return).



# Recursive inclusion

To prevent recursive inclusion, every .h/.hpp file must begin by :

~~~~~~
#pragma once
~~~~~~

# Comments

Every method has to be comment, with all parameters, return value, exception that can occur.
No such comment is required in the .cpp file. Avoid comment at both side, as it becomes unmaintainable.

~~~~~~
//--------------------------------------------------------------
/// \brief         Used to initialize FileUploader
/// \param [in]    parameters : fileUploader initialization parameters
/// \return        true if initialization successful
/// \throw         CUploadServerNotJoinable exception if upload server not joinable
//--------------------------------------------------------------
bool initializeFileUploader(const CClass & parameters);
~~~~~~

Code should never be commented. However, if it's needed to test purpose, prefix it by "TODO", to be easy to find and fix it (some IDE have a task list that list all "TODO" occurrences).