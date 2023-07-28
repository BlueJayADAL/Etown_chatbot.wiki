
---
## 5/22/2023

**Goal**: Initialize the chatbot webpage inspired by [LangChain Chat - Next.js](https://github.com/zahidkhawaja/langchain-chat-nextjs). 

- Copied the template from [Zahid Khawaja](https://github.com/zahidkhawaja/langchain-chat-nextjs). Ran into some issues with his API implementation. Question on how to format the .env file.
- Managed to get the bot working using code from [mayooear](https://github.com/mayooear/gpt4-pdf-chatbot-langchain).

---
## 5/23/2023

- Spent time learning about training ai. I followed a tutorial by [Arjun Sha](https://beebom.com/how-train-ai-chatbot-custom-knowledge-base-chatgpt-api/) and managed to get responses in another application based on training data from [NLPTalk](https://github.com/MattGroho/NLPTalk). 
- Next I want to implement this training data into this application. Before this happens we should expand upon the training data.
- I also spent some time eliminating the pdf/source document code as I do not see it being useful for the Etown Chatbot
---
## 5/24/2023

- Created basic flowchart of chatbot program
- Looking into how we can use training data and old chat data to more efficiently answer questions. Right now we are searching the Pinecone Vector storage for useful information but we are not sending anything to be stored in pinecone.
---
## 5/25/2023

- Re-added some of the pdf functionality and ingested data from [NLPTalk](https://github.com/MattGroho/NLPTalk/blob/master/data/EtownQAData.csv) so now the bot can find that information in the Pinecone Vector database when it searches for relevant information
- Spent time researching MondoDB as we are planning to use it to store questions asked by users so we can better understand what questions people want answered about Etown and what knowledge we should be providing to the bot so it can answer more effectively
---
## 5/26/2023

- Managed to somehow break everything. Now I am having trouble with Pinecone. I tried to wipe the vectors because I wanted to shrink the text chunks when ingesting. I tried creating a new index but it does not seem to work.
- Also struggling to get MongoDB to work as a place to store questions.
---
## 5/30/2023
**Goal**: Get MongoDB working for user questions.

- Over the weekend I managed to fix my issues with Pinecone. Apparently it is just finicky and the indexes do not always work when created. I saw other people were having similar issues so in order to fix I just created a new index until it worked.
- I was having a lot of issues with storing questions in MongoDB. after spending most of today on it I figured out that the way we were trying to do it does not work directly in the browser. Changed it to work like an API route and it is sending user questions to the database now that the function is being handles on the database side.

**Issues**: Wrong implementation of mongoDB that was not compatible when working directly in the browser.

---
## 5/31/2023

**Goal**: Feedback functionality of chat responses

- Added a report button on bot responses. If a response is incorrect or uninformative, the user can click on the report button and it will send the question the user asked and the response to a different mongoDB collection named badResponse.

**Issues**: I have a very minor css issue that makes the bot responses wrap the last word of each response

---
## 6/1/2023

**Goal**: Research other LLMs

- Fixed a bug with the reports button
- Spent time learning about other LLMs other than GPT
---
## 6/2/2023

- Ensured that the bot was using the answers stored in the vector storage to generate answers
- Continued research on PaLM2
---
## 6/5/2023

- Spent time reading about how to evaluate the quality of a chat bot
- Spent some time testing for weak spots on the chat bot. Struggles with more specific questions about departments and only knows some of the buildings.
- Created a google form for people to fill out at the breakfast event tomorrow.
--- 
## 6/6/2023

- looked into dataset for chatbot and how to evaluate our chatbot
- helped Josh model cube + marker
- starting to look into connecting josh's program to mine
---
## 6/7/2023

- Did a lot of reading trying to figure out hot to get sockets to work in my program
- Having some problems but hopefully they will be resolved tomorrow
---
## 6/8/2023

- Still struggling with sockets.
- I am going to move on to trying HTTP requests because chatGPT suggested that as being an easier way
---
## 6/9/2023

- Managed to get a program working that will send a message to my chatbot and receive a message back.
- Josh and I think he will be able to implement this but currently we have only tested using this on my machine because my bot is locally hosted
---
## 6/13/2023

- Deployed the chatbot on the google cloud. Still have a lot of issues with it, I don't have the necessary permissions to view so I deployed it on my own to see if it worked and I can access the site but there are some server issues so I will have to figure that out.
- Hopefully I will have this figured out soon so Josh can send requests and I can focus on looking at the dataset.
---
## 6/16/2023

- I have the chatbot hosted [here](https://error-54odydxkuq-uc.a.run.app/). It is a little slow sometimes but Josh was able to connect to my api.
- It was very slow at first because of the mongodb but we changed the access and I think it is running quite a bit faster although still not super fast.
- I also spend some time this week on the dataset.
---
## 6/20/23

- Worked on creating finetuning data. Going to take a long time but hopefully it will help with accuracy and increased speed.
---
## 6/21/23

- Spent all day on the fine tuning data. have a lot of stuff in there but definitely need more
- hoping to get almost all of it done by friday
---
## 6/22/23 - 6/26/23

- Spent almost all of my time on the data set.
---
## 6/27/23

- Ingested the new dataset into the vector database.
- The bot works well giving correct information most of the time and not always giving the same exact answer.
- The only issue is for some reason there are a couple things in the data set that the bot claims to not know (for example it claims to not know that betty rider is the president)
- goals for this week will be to get the presentation to a good state for friday and try to get the bot a better domain name.
---
## 6/28/23

- Josh and I have a general layout and idea of how we want the presentation to go.
- Tomorrow we will do a run through with Dr. Wang and make some adjustments. Tomorrow will mainly be practice for the presentation on Friday
---
## 6/29/23

- Pretty much have the presentation where we want it. Hopefully everything goes smoothly tomorrow.
---
## 6/30/23

- Presentation was good except our VR demonstration video didn't play audio.
---
## 7/5/23

- Looking into Google bard, and how to go about evaluating our chatbot
- Also it is time to start writing our paper
---
## 7/6/23

- We got a little bit of our paper done. Needs a lot more work but we will get there
---
## 7/10/23

- made a series of questions and ran some tests on the chatbot to test accuracy
---
## 7/18/23

- Been doing a lot of testing and preparation for the presentation on Thursday
---
## 7/19/23

- Fine tuned the presentation so we are all ready to go for tomorrow.
---
## 7/20/23

- Presentation went well at Landmarks! Everything flowed smoothly and I think we answered all of the questions well. It was also fun to check out everyone else's projects!
---
## 7/24/23

- Josh and I are mainly focusing on the paper for now
---
## 7/25/23

- We have gotten pretty far with the paper. Just having one issue with formatting certain diagrams on the page.
---
## 7/26/23

- Still Focusing on paper. Just need to get a lot of work done on the related works section.
---
## 7/27/23

- Changed the flowcharts to look better
- Fixed up some other minor issues with the paper
- Worked on my personal reflection a bit
- Also updated Web ReadME file
---

## References:
1. [LangChain Chat - Next.js](https://github.com/zahidkhawaja/langchain-chat-nextjs)
2. [GPT4 & LangChain Chatbot for large PDF docs](https://github.com/mayooear/gpt4-pdf-chatbot-langchain)
3. [How to Train an AI Chatbot With Custom Knowledge Base Using ChatGPT API](https://beebom.com/how-train-ai-chatbot-custom-knowledge-base-chatgpt-api/)
4. [NLPTalk](https://github.com/MattGroho/NLPTalk)
---

