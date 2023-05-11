Welcome to the Handwriting_trainer_robot wiki!

### Important Files:
- menuDemo.ino : User interface program allowing user to create 1-5 letter words with push buttons.[ Demo Link](https://youtube.com/shorts/bXTTlZf-oNg)
- motorDemo.ino : Program showing full wired and soldered system with stepper motors and motor controllers. [Demo Link](https://youtube.com/shorts/w6saYF64HGQ)

# Design 
- Want to create my own writing machine in order to educate children on the correct way of writing letters.
- User will be able to create their own word through push buttons and lcd. Once the user has create their selected word, machine will draw out letters according to its pre programmed path. This pre programmed path will show the user the correct way of writing letter.
- Design Inspiration:

![](https://github.com/brendan-mclaughlin/Handwriting_trainer_robot/blob/main/designIdea.jpg)

- Mechanical Design: 

![](https://github.com/brendan-mclaughlin/Handwriting_trainer_robot/blob/main/mechanicalCNC.png)



## Updates
- Receipt Paper and laser idea out of picture. After research, discovered that will need a high powered laser pointer to heat up paper. Also would take a long time to get paper hot enough.
- Shipping issues with servo motor. Shipped to Cincinnati then shipped to different state
- Have most menu code written and ready for parts to be built. 
- Received motors and motor controllers about a week and a half from Demo day. Decided to not create 3D printed models or purchase rest of construction materials. Already had to pay extra to receive motors in mail ASAP after they were shipped to wrong state. 


## Materials: 
- Nema 17 Bipolar Steppar Motor 5V 1.33A Current Draw [Link](https://www.omc-stepperonline.com/nema-17-bipolar-1-8deg-22ncm-31oz-in-1-33a-2-8v-42x42x34mm-4-wires-17hs13-1334s)
### Motor Wiring Configuration 
![](https://github.com/brendan-mclaughlin/Handwriting_trainer_robot/blob/main/motorPins.png)

-  L293D Motor Controller [Link](https://www.amazon.com/Gumps-grocery-Push-Pull-Four-Channel-Driver/dp/B081GFH83P/ref=sr_1_4?hvadid=616991213234&hvdev=c&hvlocphy=9015640&hvnetw=g&hvqmt=e&hvrand=14753937553509412275&hvtargid=kwd-31122329052&hydadcr=26613_11715044&keywords=l293d+ic&qid=1681441348&sr=8-4)
![](https://github.com/brendan-mclaughlin/Handwriting_trainer_robot/blob/main/motorControllerPins.png)

## Current State
- Completed interface with motors and controllers, allowing for full control of individual motors
- User interface created allowing user to create a word containing 1-5 letters. This interface will eventually be used to send complete word to priting program which will draw out each letter.

## Issues and Future Work
- Shipping issues where motors were attempted to be delivered to different state. Resulted in about a 2 week delay.
- Realized very quickly that if I used 16 pin LCD that I would not have enough digital or analog pins to create whole system. My work around was to use an I2C lcd which would require about 1/4 of the pins. By the time I realized this, I already knew that I could not finish project so I decided to have 2 demos instead. A motor demo and a LCD menu demo.
- When wiring up LCD and stepper motor together, there is not enough power to keep both of them running. Whenever the motor runs, the LCD flashes and messages are not able to be seen. There was also not enough power to run both motors at the same time 
