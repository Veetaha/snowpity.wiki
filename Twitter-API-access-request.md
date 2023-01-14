Here are the questions I had to address from Twitter to get access to their APIs.

## 1. The core use case, intent, or business purpose for your use of the Twitter APIs.

> Please note, “business purpose” in this context includes uses not necessarily connected to a commercial business. We require information about the problem, user story, or the overall goal your use of Twitter content is intended to address.

Let's understand the problem my application (Telegram bot) is intended to solve.
I am extensively ["dogfooding"](https://en.wikipedia.org/wiki/Eating_your_own_dog_food), i.e. using my own product (Telegram bot), so I can make the following statements with high confidence:

- Telegram users frequently share images/GIFs/videos (media) from artists, that post their content on Twitter.
- Telegram users share images from Twitter by right-clicking on them, copying and pasting into the Telegram chat.
- Telegram users can't easily share GIFs and videos from Twitter, so they either don't do this or paste the link to the tweet forcing everyone in the chat to switch the context to the browser and view the GIF/video there.
- Telegram users generally don't like switching the context, so they usually ignore bare external URL links when quickly scrolling the chat.
- Telegram users almost never paste the link to the source web-page (e.g. Twitter website) where they found the media they share.
- Telegram users sometimes ask questions in chat "Where did you get this image?", but people often forget where they found the media they shared. They even forget the platform (Twitter, Derpibooru, Deviantart, etc.) where they found the media.

My Telegram bot addresses all of the problems above, and I plan to address even more problems in the future. Here is a non-exhaustive list of problems I am intended to solve with my Telegram bot in the future:

- Telegram users generally don't like switching the context, and thus they don't like and retweet Twitter's tweets, when looking at media shared from tweets in the chat. Here is [an issue about this](https://github.com/Veetaha/snowpity/issues/35) in my Github repository.
- Artists don't know how their media is shared outside of the platform they use (like Twitter). If people copy and paste their media in Telegram, they never know about that, and can't see the statistics of how many times their media was shared in Telegram. Here is [an issue about this](https://github.com/Veetaha/snowpity/issues/33) in my Github repository.

> If you are a student, learning to code, or just getting started with the Twitter APIs, please provide details about potential projects, or areas of focus.

I am not a student, I am a power-user developer. This is my passion side project I do in my free time.
In my real job, I am employed as a team lead developer focused on writing backend services with Rust language in the cloud.

My area of focus is empowering artists and their fans with the tools to efficiently share art creations and to get artists their deserved recognition.

## 2. If you intend to analyze Tweets, Twitter users, or their content, please share details about the analyses you plan to conduct, and the methods or techniques.

> Note that “analyze” in this context includes any form of processing performed on Twitter content. Please provide as detailed and exhaustive an explanation as possible of your intended use case.

One can consider collecting statistics of how "how many times a tweet was shared in Telegram" as analyzing Twitter content. My application will provide users with the means of querying the following information:

- Number of times a particular media from Twitter was shared in Telegram
- Aggregated number of times media from the artist was shared
- Statistics per kind of telegram chats where the arts were shared: private/public group, private/public channel, private messages etc.

I am not planning to conduct any kind of scientific research, that requires a dump of millions of Tweets. My analysis will be bounded by giving artists information on how popular their creations are among Telegram users. They can use that information in their own discretion.

## 3. If your use involves Tweeting, Retweeting, or liking content, share how you will interact with Twitter users or their content.

In the future, I plan to implement a feature where users will be able to like and retweet the art that was shared via my bot right from Telegram. The users will be able to click a button to like, and a button to retweet from the Telegram chat, and my bot will do that for the linked tweet using the access token obtained from OAuth 2.0 Authorization Code Flow with PKCE.

Here is an example of a similar feature implemented by another bot (I don't own that bot), which provides functionality similar to my application. The feature of liking and retweeting from Telegram will look like this:

<img src="https://user-images.githubusercontent.com/36276403/212489582-923e9f23-4ef9-49e3-8013-52a5b3ef9311.png" width="300"/>

The users will be able to press 'like' and 'retweet' buttons directly under the message.

## 4. If you’ll display Twitter content off of Twitter, please explain how, and where, Tweets and Twitter content will be displayed to users of your product or service, including whether Tweets and Twitter content will be displayed at row level, or aggregated.

The media from Twitter's tweets will be displayed to the users in Telegram chats. I am unsure what "displaying at row level or aggregated" means. I will forward the image from Twitter to Telegram as a message in Telegram, and add captions to that message that contain https://twitter.com links to the tweet where the media originates from. You may also see an example of bot usage and how content is displayed to users from another platform (derpibooru) here:

https://user-images.githubusercontent.com/36276403/209577979-b0ace368-4bea-4a10-a687-d3f24cbed6a2.mp4

The same approach will be taken with Twitter.

## P.S.

I am currently using an API token obtained from my friend from Georgia. They got access to Twitter API without going thru this approval process. I, as a citizen of Ukraine, for a reason not known to me, have to go thru this process, which seems unfair to me. Could you explain why I can't get essential API access, without going thru this process, which is exhausting? Again, my friend didn't have to go thru this process and got essential API access immediately.