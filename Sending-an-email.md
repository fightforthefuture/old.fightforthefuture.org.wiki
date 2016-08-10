*This page covers three parts: loading a new email, reviewing stats, and duplicating a previous email either as the winner of a subject test or as a kicker. There's a separate section with step by step documentation for the order for rolling through the list and specific targeting.*

#Loading a new email!#

So you wrote an email in google docs, got some people’s eyes on it, and now you want to load it up into Action Network. Well, it’s ABC… It’s easy as 1 2 3... 4 5 6 7 8.

1. **Hover over the “Start Organizing” dropdown and click “Create Email.”**

   ![](https://s3.fightforthefuture.org/img/documentation/click-create-email.png)


2. **Add a subject line, sender, and enter the body content!**

   If you want to test multiple subject lines against each other, hit the green plus to add additional subject lines! Don't add too many, though — statistical significance is important.
   
   ![](https://s3.fightforthefuture.org/img/documentation/add-more-subjects.png)
   
   Note: There’s a strong preference for actually dropping in the HTML code, rather than using the WYSIWYG editor. If you don’t, it’ll be okay, but there’s more likely to be a weird display issue.

   If this is a donate email, make sure you are using the correct links! This is the format: https://donate.fightforthefuture.org/page-1/?utm_source=ActionNetwork&utm_medium=email&utm_campaign=BroadCampaignName&tag=SpecificCampaignEmail 

   If you want more details, [see this wiki page on building links!](https://github.com/fightforthefuture/fightforthefuture.github.io/wiki/Building-Links)

   If you want your link to look like a button, [see this wiki page on buttons in emails!](https://github.com/fightforthefuture/fightforthefuture.github.io/wiki/Buttons)


3. **Hit “Save and Target Your Email”**


4. **Targeting time! Here are the basics:**

   *Read this to understand basics of how to target within Action Network. For step by step documentation on how to target and rolling through the list SEE below.*

   * We want to send to people who have engaged with us recently, because it improves our deliverability.

   * We want to email recent sign-ups, because we want to make sure they engage with us as soon as possible — the longer we wait, the less likely they are to engage.

   * We want to use our best content to re-engage the less active part of our list.  

   * Action Network sets up targeting on two big sides — include and exclude. On the "Include" side, between fields operate like an AND operator, and within a field operates like an OR operator. On "Exclude," however, each field operates like it has an OR operator between them.

      For example, if you select the action page “Save Security” and then mark only people who have subscribed in the last 10 days, you will only get people who have Subscribed in the last 10 days who also signed the Save Security petition (which is a smaller number than just signed the save security petition).

      If, however, you selected both the actions “Save Security” and “Reform the DMCA,” you would get all the people who signed either or both of those petitions (which is a larger number than either page individually).

      If you would like to do something that doesn’t follow that guideline, you need to use a query — which lets you set up operators however you want.
      
      **More info on ActionNetwork targeting is available [here](http://help.actionnetwork.org/hc/en-us/articles/203846575-Targeting-your-email).**

      **More info on our own internal targeting practices is available at the bottom of this document.**



5. **If you’re running a test, select a “random limit.”**

   This is the total universe of people who will be tested to — if you’re running a subject line test with 3 subjects and want each subject to be sent to 10,000 people, this limit should be 30,000. It is the total universe being sent to, not the number each test gets.

   If you’ve already run the tests you want, leave this blank and it will go to everyone within the universe.


6. **Include full seed list with each send.**

   You have to duplicate the email and set target to just the seed list (otherwise any kind of limiting of targets won't send to full seed list) and send this email right after sending your normal email. This lets us see inbox placement in return path. i know this sucks. 


7. **Hit “Save, Preview, and Send.”**

   If you have already targeted your email and did not change any of the targeting, DO NOT HIT THIS BUTTON. Hit the little red hyperlink that says, “Preview & send, don’t recalculate.” If you hit The Save, Preview, and Send it will run the targeting again, but only after the last one finishes — which means if you set up complicated targeting you will be waiting for a while.
   
   ![](https://s3.fightforthefuture.org/img/documentation/targeting-navigation.png)

   On a related note, don’t hit the back button while you’re working on an email. Ever. Use the links at the top of the page to navigate to the part you want to edit. It works to do the targeting and then hit the "write" link at the top to make further edits. When you do this, you need to click back through targeting, but you don't need to re-calculate.  


8. **DOUBLE CHECK EVERYTHING.**

   Send a proof to yourself, and read it to catch any typos or weird phrasings. Double check the links. Open it on your phone and do the same. Then send it to another member of the team, and have one of them give the email a final proof. Once those things happen, 

   Check the targeting at the bottom, and make sure it looks right.
   
   ![](https://s3.fightforthefuture.org/img/documentation/final-targeting-page.png)


9. **Hit send.** 

*Unless you're authorized to do final sends, ping Sarah (or Holmes/Tiff) to double check and send.*

   Hit send! Then hit the button again and confirm the send! Now that you’re on the manage page, you should rename your email so that you can easily tell which email is which. Name it with what the email is about, include if it was a subject test, and the targeting (format: Issue area / specific hook / phase of rollout / target / how many i.e. TPP / NYT Lame Duck / initial test / 20K).
   
   ![](https://s3.fightforthefuture.org/img/documentation/manage-email-page.png)

**Pitfalls:**

* PROOF YOUR EMAIL. Read it carefully and read it on multiple devices. Try skimming it, too, and see how that feels. Check your links.
* DON’T HIT THE BACK BUTTON. If you need to go to a previous page on the email building, like from targeting back to writing, use the breadcrumb navigation! 
If you use the WYSIWYG editor, you’ll lose almost all your formatting when you paste it in from a google doc — but the links will stay. Make sure you get the formatting in.
* The random limit is the total email universe — if you have 3 subjects and a random limit of 30,000 is set, each email will be sent to 10,000.
* If you go to the targeting page and save your targeting a second time, it will run the targeting again even if you didn’t change anything. Sometimes it takes a long time. That means if you don’t know your targeting, don’t skip this and don’t load something random — use the nav on the bottom to send yourself proofs and wait. Similarly, if you already entered targeting, don’t hit save and preview — use the red hyperlink text to go to the preview without re-saving the targeting.
* You cannot do body testing in Action Network — what you have to do is set up two different emails and make sure the emails exclude each other in the targeting, and send them at about the same time.
* If the reply-to field is blank, fill in team@fightforthefuture.org. That said, it's likely if it's blank you have not set your default page to FFTF, which you should (your profile page has that option).


#Looking at the stats from an email! How’s it doing?#

So you sent something. Want to see how it’s doing? How it did?

1. Check it out on the main page. Click on “Emails & Reports,” find the email, and hit, “Stats.” 

   If you’re comparing multiple, you can hit stats and expand data for multiple.

   **IMPORTANT NOTE:** Clicks and click percentages include people who unsubscribed. Make sure when you’re comparing numbers that you remove the unsubscribes before comparing.

2. If you’re looking for more complex stats, or want to compare how subject lines did in a subject line test, click, “Manage.” Then, on the new page, hit “Subject Testing.” It’ll load out each one with the basic information.

   Keep in mind, open rates are NOT the only thing to compare — you should be hoping for a statistically significant difference in clicks because you don’t just want the most opens, you want the right people (action takers) to be the ones who open it.

   **Here’s where you can get a basic test about significance: [http://www.mrss.com/toolshed/chi-squared-test-2/](http://www.mrss.com/toolshed/chi-squared-test-2/)**


3. You can get a lot more information by looking through the tabs on the manage tabs — they all have different information that may be useful. 

**Pitfalls:**

* Be statistically significant. Use this calculator: http://www.mrss.com/toolshed/chi-squared-test-2/ 
* There’s a delay sometimes in the stats. It’s frustrating. Give it at least an hour.
* Subject lines are sent in order — that means if you look in 5 minutes, usually the first one is going to run away with it because it’s been in people’s inboxes longer.
* Clicks include unsubscribes. Don’t accidentally pick the winner as the highest click that’s only the highest click because of a ton of unsubscribes!

#Duplicating an email! Kickers and Subject Winners!#

So you ran a test, have a winner that’s statistically significant, and want to roll it out to more people. Or you sent an email a few days ago and it did fantastically so you want to send it again to folks to get more actions. Here’s what you do.

**DUPLICATING A SPECIFIC SUBJECT LINE:**

1. Go to the subject line test on the email (manage group → emails & reports → “manage” the email → Subject line testing tab — more detailed steps are above in the stats bit)
2. Find the winning subject line, and hit duplicate and exclude!
3. Check targeting — the baseline is that you want to exclude everyone who already got the email. So in the exclude column, go to "email" and select the subject line test. All the subject lines were rolled into one email, so you only have to select one email.
4. Proof the new email, run it by someone else on the team, and ask Sarah, Holmes or Tiff to send, unless you are authorized to send.

**DUPLICATING A WHOLE EMAIL**

1. Go to “Emails & Reports” and hit “duplicate!”
2. Adjust targeting — depending on who you're sending the kicker to, this will vary. Usually, though, we go to "email openers" and exclude people who opened the original email. Sometimes, we're kicking to everyone who didn't sign a particular petition, in which case you go to "actions" and select the petition.
3. Proof the new email, run it by someone else on the team, and ask Sarah, Holmes or Tiff to send, unless you are authorized to send.

**Pitfalls.**

* The targeting. Don’t forget to exclude folks who should be excluded. It’s easy to do. Don’t forget.
* If you duplicate a subject line winner from the actions & reports tab, rather than the subject line stats tab on the emails manage page, you will duplicate all the subject lines into the new email. You probably don’t want to send an identical test again.
* Don’t forget to change the name of the email! You want to be able to tell different emails, targets, etc apart easily without having to click into the manage section of the email.

#Email sending schedule and targeting specifics for each step#

*This is step by step documentation for sending and targeting*

**Definitions**

Active = Opened in last 180 days

Recent subs = subscribed in last 30 days

Outer tier = Opened in last 270 days

Last tier = rest of list

1. Test best (your guess) subject and content to 20k chunk of active list. If meets threshold, go to step 2.

   Targeting: Include - open activity: 1 in last 180; Exclude - Subscription date: 30 days or less, "seed list" tag, "Get less emails" tag; Random limit: 20k

   AFTER 1 HOUR, go to the "thresholds and goals" tab [here](https://docs.google.com/spreadsheets/d/1HcLcqU02o597SZo8JecWIeIZuT-TO9BKLTKQweQGLRo/edit#gid=1600928709)and enter in the results to the far right. Pro tip: Set a phone alarm so you don't lose track of time.  And if you're not ready to analyze results, take a quick screen shot. If your email exceeds thresholds, send further. If it doesn't or if it's close, abandon or make tweaks and test again. KEEP IN MIND that clicks include unsubs so to get a true click rate you need to subtract unsubscribes.


2.  Assuming your email meets the 1-hour threshold, duplicate and exclude the previous email to run a subject test. Target another chunk of the active minus recent (10-20k chunk per subject and depending on how fast you need results - more emails will give you data likely to be statistically significant sooner). Check back in an hour.  If the email continues to meet thresholds, go to step 3. 

   Targeting: same,  Exclude - Emails: previous test email, Random limit: 10-20k per subject

   To see data on subject test, click manage email and then hit subject button.  Look for both opens and clicks.  Use the M+R [tool](http://www.mrss.com/toolshed/chi-squared-test-2/) to help you to confirm that the results from the best are statistically better than the next best performing.


3.  From the subject data page, duplicate and exclude the winning subject email, and send to rest of active minus recent, then go to step 4. 

   *If you want to test two different versions of content that would be step 3.1. Use the winning subject and send to two different chunks of the active list.*  

Also, duplicate the exact email and send to the "seed list" tag.  

   Targeting: same,  Exclude - Emails: ALL previous test emails, Random limit: none


4.  Duplicate and exclude email to send to recent subs with a more basic intro for email. For any particularly large chunk of new subscribers in a different issue area, add a topper that intros the new issue area specifically, and relates it the issue they joined on if possible. If you have a big chunk, send a smaller test first to see if it meets threshold.  Then go to step 5. 

   Targeting: Include - Subscription date 30 days or less, Exclude: ALL previous test emails, Random limit: 20k


5.  Duplicate and exclude to send a 20K chunk to outer tier (opens in last 9 months) with topper for issue area if there are clear issue area chunks i.e. send a TPP email to copyright tags. If it meets threshold, send to rest of outer tier. 

   Targeting: Include - open activity: 1 in last 270 days, Exclude: ALL previous emails, Random limit: none

Also, duplicate the exact email and send to the "seed list" tag.  


6.  Duplicate and exclude to send to a 20k chunk with topper for issue area if there is a clear distinction/big chunks, if ok go to rest of rest of list.

   Targeting: Include - Tags: issue and donor issue, Exclude: choose specific previous test emails, Random limit: 20k

Also, duplicate the exact email and send to the "seed list" tag.  

Success in touching all of the list!
