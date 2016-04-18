*We use links in all our emails — if you don't have a link anywhere, you're probably doing it wrong. This page has info on the right way to build your links, and how you can get fancy with donate page links.*

#Building links for Emails#

1. **The anatomy of our links**

   When building an email, we should include google tracking information so that we can understand how people engage with our content.
   
   Generally, this is the anatomy of our links: https://www.fightforthefuture.org/2016/PETITIONNAME?utm_source=ActionNetwork&utm_medium=email&utm_campaign=BroadCampaignName&tag=SpecificCampaignEmail 

   An example from a recent campaign is this: https://www.fightforthefuture.org/2016/comey-resign?utm_source=ActionNetwork&utm_medium=email&utm_campaign=AppleVsFBI&tag=comey-resign

   Donate emails follow the same structure, but they begin with https://donate.fightforthefuture.org/page-1/ instead of https://www.fightforthefuture.org/2016/PETITIONNAME.

2. **Donate emails have lots of cool tricks.**

   Generally, when we start a donate email with https://donate.fightforthefuture.org/page-1/, people are linked to the first page of our donate form. We can do lots of cool things, though, with donate links by adjusting information in the link.
   
   **When you want to get fancy with the links, your base string becomes https://donate.fightforthefuture.org/?**
   
   Here's how you can get fancy:
      * Make the default be monthly: add frequency=month
      * Make the default be annually: add frequency=year
      * Set an amount (which links to page 2): add amount=5 (or 10, or whatever amount you want)
      * Set an amount for a monthly donation (which links to page 2): amount=5&frequency=month
      * Set an amount for an annual donation (which links to page 2): amount=5&frequency=year
      
   Remember, after the basic link to donate, ? sets off that you are adding something important to the string. Then between each piece of information, use an &. An email that links directly to page 2 with a $25 annual donation would look like this: [http://donate.fightforthefuture.org/?amount=25&frequency=year/](http://donate.fightforthefuture.org/?amount=25&frequency=year/). With link tracking, though, the full link should be: ```http://donate.fightforthefuture.org/?amount=25&frequency=year&utm_source=ActionNetwork&utm_medium=email&utm_campaign=BroadTag&tag=SpecificTag```

   **You should include link tracking from part 1 in donate emails.**

3. **A Nifty Link Builder**

   Once you have the hang of our structure, you can use [this tool from google](https://support.google.com/analytics/answer/1033867?hl=en#url_builder_form) to build your links.