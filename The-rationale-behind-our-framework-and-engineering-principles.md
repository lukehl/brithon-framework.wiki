When I tried to redesign the system and create a framework, I knew I had to find some new ways to tackle the problem of software complexity rather than using the so-called OOP techniques.

Then I began to do my research. I dig out some email threads between Alan Kay and others discussing about OOP.

http://userpage.fu-berlin.de/~ram/pub/pub_jf47ht81Ht/doc_kay_oop_en
http://c2.com/cgi/wiki?AlanKayOnMessaging

Alan Kay answered some questions on what OOP is. Some words in his answer really astonished me since he was the scientist introducing the OOP concept.
 
"...I thought of objects being like biological cells and/or individual computers on a network, only able to communicate with messages (so messaging came at the very beginning..."  "...I didn't like the way Simula I or Simula 67 did inheritance (though I thought Nygaard and Dahl were just tremendous thinkers and designers). So I decided to leave out inheritance as a built-in feature until I understood it better..."  "...The second phase of this was to finally understand LISP and then using this understanding to make much nicer and smaller and more powerful and more late bound understructures..."  
"...OOP to me means only messaging, local retention and protection and hiding of state-process, and extreme late-binding of all things..."  "The original Smalltalk at Xerox PARC came out of the above. The subsequent Smalltalk's are complained about in the end of the History chapter: they backslid towards Simula and did not replace the extension mechanisms with safer ones that were anywhere near as useful."    
 So the OOP defined by Alan Kay is about messaging other than method call, extreme late-binding other than polymorphism using inheritance. While most developers learn OOP concepts from C++, Java and similar languages which are derived from Simula, the big ideas behind the real OOP have been discarded.

So far we are talking about academic thoughts on OOP. But our question is how to tackle the problem of software complexity. It should be more than just thinking of OOP. I wondered whether there were better solutions in the industry. 

After I learned the deep thoughts from three master minds, The answer became positive. The three persons were Paul Graham, Rich Hickey and Joe Armstrong.

Paul Graham, co-founder of Viaweb and Y combinator, is a lisp advocator. He wrote many essays on startups and software development. Here is a famous one.
http://www.paulgraham.com/avg.html

Rich Hickey is the inventor of Clojure. His thoughts on programming almost lay the foundation of our framework. Here is the rationale of Clojure. 
http://clojure.org/rationale 

Joe Armstrong is the inventor of Erlang. He wrote an essay whose title is "Why OO Sucks". It gave me full confidence that my understanding was correct and we were moving toward the right direction.
http://harmful.cat-v.org/software/OO_programming/why_oo_sucks  
 