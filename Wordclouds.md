For representing each song as a wordcloud we used wordcloud2 which creates a tag cloud/Wordle presentation on 2D canvas or HTML. (https://github.com/timdream/wordcloud2.js/)  

Before being processed into a wordcloud the song lyrics are normalized. Punctuation and stopwords are removed. As stopwords we used the English stopwords from NLTK and a list of song-stopwords we determined ourselves (for example 'oh' and 'ah'). 

Because the pre-processing of the lyrics for creating the wordcloud took really long and we wanted the search results to be displayed as fast as possible, we decided to clean the song lyrics in our data-file. So now we have access to the clean lyrics via elasticsearch and the code only generates the wordcloud. 

The wordclouds work as they are supposed to and contain important keywords giving the user a good sense of what the song is about. Generating the wordclouds does not slow down our search and improves the user's ability to recognize relevant results more quickly. 

The page for each point should contain, all rather briefly,  

What you did and why you choose to do it in your special way.  

Examples of what works, and what does not work (very well).  

An evaluation of the quality of your work in 3-4 sentences.  

Clickable links to a live working demo are highly appreciated.  
