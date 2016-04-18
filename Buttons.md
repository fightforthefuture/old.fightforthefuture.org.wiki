#Including buttons in your email#

1. **Set up a normal donate link with the tracking code and text you want for the button**

2. **Go into HTML mode in the Action Network email editor**

3. **Locate the source code for your donation link.**

   Your link will look like this:
    
   ```<a href="https://donate.fightforthefuture.org">Chip in $5</a>```

   You need to paste a block of style info to make the link look like a button. This code goes within the first tag.

   ```style="display: block; margin: 25px auto; background: rgb(25, 120, 200) none repeat scroll 0% 0%; border: 1px solid rgb(25, 111, 184); font-size: 22px; padding: 15px; color: white; text-decoration: none; text-align: center; border-radius: 5px; max-width: 250px;"```
   
   Ultimately, your link should look like this: 
   
   ```<a style="display: block; margin: 25px auto; background: rgb(25, 120, 200) none repeat scroll 0% 0%; border: 1px solid rgb(25, 111, 184); font-size: 22px; padding: 15px; color: white; text-decoration: none; text-align: center; border-radius: 5px; max-width: 250px;" href="https://donate.fightforthefuture.org">Chip in $5</a>```
   
   Which creates this:
   
   <a style="display: block; margin: 25px auto; background: rgb(25, 120, 200) none repeat scroll 0% 0%; border: 1px solid rgb(25, 111, 184); font-size: 22px; padding: 15px; color: white; text-decoration: none; text-align: center; border-radius: 5px; max-width: 250px;" href="https://donate.fightforthefuture.org">Chip in $5</a>

4. **Send yourself a proof to make sure it worked.**