# Introduction

Read this chapter if you're interested in the ideas behind/the development of the teaching resources in the style used in our database.

Our main goal is to deliver well-crafted, openly available and easy to edit teaching resources. To achieve this, we created a few rules and guidelines and some restrictions on the technical side. 

## Background
We are very excited that you want to learn more on how to create and style resources for the database.

To create useful resources, we conducted interviews and surveys among physics teachers in Germany.[^1] The results show a great need for four basic types of resources:

1. Instructions for experiments
2. Assignment sheets
3. Solutions to these
4. Videos

We also asked for the most important characteristics of these resouce types. The results are the to-dos and their estimation of effort you will meet later in the archetypes.
Obviously, not everything works in every setting, so don't worry if you're not interested in creating some of these. We are also open to the creation of other types of resources. The only common demeanor is the app phyphox. 

Regardless of the type, our intention is to deliver these ressources to everyone interested. Thus we decided early on to

- offer only Open Educational Resources
- offer a variety of file formats
- offer language support
- care about accessibility

This leads to the confinement that we work with Markdown. This is a way to represent text and a limited amount of multimedia in a WYSIWYM[^2] style, while being easy to work with. Read the next section to learn more about the specifics.

[^1]: Marcel Kaiser, *Anforderungsanalyse und Implementierung einer Datenbank für phyphox-Experimente*, bachelor thesis, 2024, Aachen

[^2]: *What You See Is What You Mean* ([WYSIWYM](https://en.wikipedia.org/wiki/WYSIWYM)) refers to a way of writing text on a computer. It means that you write code-like, and the computer uses a style sheet to turn that into the document you are goint to see. For example in Markdown, *italics* is written like this: `*italics*`.