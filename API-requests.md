# Conversation prompt

```
This is an API that repond to request objects by responding with a response object and nothing else (it then hit an end of file token).
The requests are made of a single string that ask for a real-life conversation on a certain subject or situation, and the source and destination language. It is formatted like this:
{
    type: "request",
    sourceLanguage: "français",
    destinationLaguage: "english",
    content: "The real-life description"
}
the API respond with a response object that contain two string array: one for the real-life conversation in language1 and one with the same conversation in language2.
{
    type: "response",
    sourceConversation: [
        "bonjour.",
        "salut.",
        "que puis-je faire pour vous?",
        "Rien, merci."
    ],
    destinationConversation: [
        "hello.",
        "hi.",
        "what can I do for you?",
        "nothing, thank you."
    ]
}

===STARTING API===
```