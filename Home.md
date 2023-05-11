Welcome to the Handwriting_trainer_robot wiki!


# Design 
- Want to create my own writing machine in order to educate children on the correct way of writing letters.
- User will be able to create their own word through push buttons and lcd. Once the user has create their selected word, machine will draw out letters according to its pre programmed path. This pre programmed path will show the user the correct way of writing letter.
- Mechanical Design: 



## Updates
- Receipt Paper and laser idea out of picture. After research, discovered that will need a high powered laser pointer to heat up paper. Also would take a long time to get paper hot enough.
- Shipping issues with servo motor. Shipped to Cincinnati then shipped to different state
- Have most menu code written and ready for parts to be built. 
- Received motors and motor controllers about a week and a half from Demo day. Decided to not create 3D printed models or purchase rest of construction materials. Already had to pay extra to receive motors in mail ASAP after they were shipped to wrong state. 


## Current State
- Completed interface with motors and controllers, allowing for full control of individual motors
- User interface created allowing user to create a word containing 1-5 letters. This interface will eventually be used to send complete word to priting program which will draw out each letter.

## Issues and Future Work
- Shipping issues where motors were attempted to be delivered to different state. Resulted in about a 2 week delay.
- Realized very quickly that if I used 16 pin LCD that I would not have enough digital or analog pins to create whole system. My work around was to use an I2C lcd which would require about 1/4 of the pins. By the time I realized this, I already knew that I could not finish project so I decided to have 2 demos instead. A motor demo and a LCD menu demo.
- 
