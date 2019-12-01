# Welcome to the search-engines-comparison-on-we-retail wiki!

This project is made from a pure curiosity of how are systems today able to handle so much data and recognize valuable information so fast and with such reliability. This is part of the Master's Thesis on Faculty of Organization and Informatics - Varaždin, Croatia.

[Master's Thesis - Implementing Search Engines in Adobe Experience Manager](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/Tadija%20Malic%20-%20Integracija%20sustava%20pretra%C5%BEivanja%20i%20Adobe%20Experience%20Managera.pdf) is available in Croatian language under the root of this project.

# Introduction
Most critical part of almost every application for user and for company is search functionality. Why is that so?

According to R.Kwok,"[Best Practice #2](https://www.apteligent.com/technical-resource/best-practice-2-maintain-a-crash-rate-of-less-than-0-25-in-your-apps-three-most-critical-userflows/): Maintain a crash rate of less than 0.25% in your app’s three most critical userflows - Apteligent", Apteligent, 2019. here are some facts:

* 500 million tweets are published in one day.
* 294 billion mails are sent every day.
* 4 petabytes of data is created on Facebook every day.
* 4 terabytes of data is created by connected cars on daily basis.
* 65 billion messages are exchanged every day on WhatsApp
* 5 million user search's are performed every single day.

You don't have to be an IT expert to realize this is much data and computer resources to handle all of this would probably be very expensive. If you relate this research with Marissa Mayer's talk on Web 2.0 conference, you would think that solution for this "big data" problem is pretty huge.

For the ones not so involved in Web 2.0 conferences, here is the recap:

**0,5 seconds of waiting time results in 20% of users terminating on their search.**
[G. Linden, "[Marissa Mayer at Web 2.0](https://glinden.blogspot.com/2006/11/marissa-mayer-at-web-20.html)", Glinden.blogspot.com, 2019.]

**The truth is that solution is not so complex as it seems, and it was made in 1999. by Doug Cutting in form of Apache Lucene search library.**

As many other things, search engines evolved with time so now we are rarely using library and creating whole search engine when there are already made open source implementations that provide whole infrastructure like **Apache Solr** or **Elasticsearch**.