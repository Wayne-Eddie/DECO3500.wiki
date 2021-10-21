_Eddie and Iris have done programming(interaction) and user testing._

# Interaction
We have two main pads for our projects: Lilypad and M5Stack Core2 ESP32 IoT Development Kit. Lilypad focuses on dinosaur eggs and human socialization, while M5 is human-to-human socialization.
## Effect
Lilypad will stick on the dinosaur egg, when two users finished the question at the same time, Lilypad will emit light to prompt the user to complete the answer. There are three different colours we designed, they are red, blue and green. Every time people get a question right, the lights will be lit up, and also as the lights get faster and faster, they eventually turn colourful.

M5 pad is the main social work in the project. To ensure the idea of "social", both users must get the question right before the next question can be played, if one of them gets it wrong, the user can "communicate" to complete the question. In addition, in order to enhance the "social" purpose, a "user finder" condition was set at the beginning of the project. The user must choose a teammate to start enjoying the project, otherwise, it will not be possible.

<img width="300" alt="social" src="https://user-images.githubusercontent.com/90500528/137925378-0310604f-fcf8-4c57-8887-ebb3462c2e42.png">

Figure: Social page


## Programming 
M5Stack

<img width="300" alt="M5Stack_1" src="https://user-images.githubusercontent.com/57164324/137933061-dfe04e4f-fb4e-47e3-8d4c-dbfd6bc9afd0.png">

<img width="300" alt="M5Stack_2" src="https://user-images.githubusercontent.com/57164324/137933203-b71c9a04-3f3b-4ad2-876e-f9ea1db4dcb3.png">

<img width="300" alt="M5Stack_3" src="https://user-images.githubusercontent.com/57164324/137933399-47fe798c-e1f6-40df-a913-690f1935ae53.png">

<img width="300" alt="M5Stack_4" src="https://user-images.githubusercontent.com/57164324/137933519-f4803d87-48f7-476d-88f8-ab83d3fae178.png">


***

Lilypad

<img width="300" alt="Lilypad_1" src="https://user-images.githubusercontent.com/57164324/137931433-51c99500-8cf1-4dde-ac9b-909d6c9e792a.png">

<img width="350" alt="Lilypad_2" src="https://user-images.githubusercontent.com/57164324/137931505-cf9a5dde-88cd-4099-a308-0eaa251f4a45.png">

<img width="480" alt="Lilypad_3" src="https://user-images.githubusercontent.com/57164324/137931617-08cfee72-778e-4627-8f8f-7e5d8d96e98b.png">


# User testing

We choose the walkthrough approach to allow users to participate in the entire interaction process, which simulates the actual museum experience. After that, we prefer to use interviews to figure out users' thoughts of the whole interaction. There are the interview questions:
* Q1: What was your first impression of this interactive mode?
* Q2: Do you like this way of answering the question (read the description and then find the answer)? Why?
* Q3: Do you think it can help you learn more about dinosaurs?
* Q4: What do you think about answering questions with partners? Which way do you prefer, answering questions independently or collaboratively? why?
* Q5: During the answer process, what do you think was your favorite, or least favorite, point in working with others?
* Q6: Apart from this way. Which way do you prefer to gain knowledge about dinosaurs? Any suggestion?

You could find more details of the interview scripts through this link on the [Miro](https://miro.com/app/board/o9J_l0zF0BE=/?moveToWidget=3074457365981144972&cot=14).
## Feedback
Through user testing, we find that this interactive mode effectively enhances the users' understanding of the exhibits. It is consistent with our aim to improve the museum experience. Users are satisfied with the design of the user interface, including background color, font size, difficulty level, and the like. They also mention that using this device is better than downloading an app on a mobile phone because the latter is time-consuming. Moreover, this device is convenient for children and the elderly. Otherwise, they may not be able to participate in the activity because they probably do not have a smartphone or do not know how to use it. They all agree that this interaction makes it easier for them to remember dinosaur knowledge than simply browsing the description. All of the users like collaborating with others to answer the questions. A user mentions that it makes her more motivated to participate and meet new people, but she also says that users should be able to choose whether to collaborate with others or answer the questions independently. 




## Future Design
There are also some areas to improve:
* The map needs to add dragging, zooming in, and out functions to make it easier for users to locate their own and find other people's locations. 
* Users mention that the waiting time for others to find the correct answer is a bit long, and they would like to see the status of others' answers displayed on the screen. Specifically, they want to know if users choose the wrong answer and try to answer again. 


In the future design, we consider adding prompts to help users understand the various states of their companions. In addition, they suggest that adding time constraints and difficulty options could make the answering process more exciting. Multilingual mode allows people from different cultural backgrounds to participate together. Moreover, instead of text-only descriptions, they want to gain knowledge from videos. Since only text descriptions were provided for this test, we considered adding more presentation methods in subsequent designs.


## Think Aloud Pluralistic Walkthrough User Testing
### Brief Description
Testers were asked to participate in a recreation of the use case of our prototype. A room was created where users would act as if it was a mini museum with 2 displays of dinosaurs and information about them. The testers would then go through the process of participating in our solution and talk out loud throughout the entire process. This was specifically done, so that we can analyse if testers hesitated at any moment whilst using the interface. Observers would note when they hesitated and after the testers completed the simulation the overseers would ask why they hesitated in certain parts of the simulation which they noted down. 

### Insights
The following feedback and insights were gained throughout the user testing of think aloud process:

- Sometimes partners would take a significantly long time to answer the question the other partner would be unsure what to do during this waiting time. To combat this issue, it was suggested by a tester for a time constraint to be applied so the other team mate is pondering over a long time and unsure what to do.

- Users sometimes hesitated between either using the buttons or the touch screen

- Some instructions were not clear enough in regards to what to do next, thus users hesitated before taking the next step. Clearer instruction were included to make the process more seamless. 