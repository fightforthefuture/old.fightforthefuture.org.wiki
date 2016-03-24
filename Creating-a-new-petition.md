Thanks to [Prose.io][10], we have the ability to keep our petitions here on fightforthefuture.org, instead of being limited to Action Network. While this does require a tiny bit more work, ultimately it’s worth it for several reasons:

1. It gives us control over the url, which gives us a more professional, legitimate appearance.
2. It gives us the ability to fully implement Vasjen’s designs without restriction.
3. We own the data. This allows us to send signups to both Mothership *and* Action Network. From a more zoomed-out view, it means if we ever decide to move on from Action Network, we won’t lose all the contact information we obtained in the time we were with AN.

[10]: https://prose.io/

### Step 1: Creating the petition in Action Network

To host a petition on fightforthefuture.org, you must first create it in Action Network.

![][00]

_You can find the “Create a petition” view by hovering or clicking on the “Start Organizing” menu_

While creating your petition, make sure to take note of the following items:

- Title of your petition
- Any additional form fields you choose—selected additional fields must be the same on both Action Network and our CMS. (default fields—both required—are email address and ZIP/postal code)

Once your petition is published, make a note of these as well:

- Tags
- Slug (usually the url-ified version of the title)

You can find them on the “manage” page.

![][01]

### Step 2: Creating the petition at fightforthefuture.org

Now that your petition is ready to receive data in Action Network, it’s time to create the page that people will visit on fightforthefuture.org.

#### Choosing a layout

There are three new beautiful layouts to choose from, thanks to designs by [Vasjen Katro][02]. It’s a good idea to decide which you are going to use, so you have an idea of what the page you’re creating is going to look like.

- White Two Column [(preview)][03]
- Snowden header [(preview)][04]
- Obamas header [(preview)][05] _Use this layout if your petition description is particularly long_

#### Getting started on [Prose.io][06]

**FIRST VISIT PROSE.IO AND CLICK AUTHORIZE ON GITHUB. DO THAT FIRST. EVERY TIME. OR YOU'LL LOOSE ALL YOUR WORK.**

(sorry to yell, but I don't want you to lose your work.)

To create a new page on fightforthefuture.org, visit `http://prose.io/#fightforthefuture/fightforthefuture.github.io/new/production/site/_petitions/YEAR`. For example, if it’s 2016, the url will be <http://prose.io/#fightforthefuture/fightforthefuture.github.io/new/production/site/_petitions/2016/>.

You will be presented with a screen that looks like this: ![][07]. First thing’s first: choosing a url. Replaced the portion that’s highlighted in the screenshot above with the slug you wish to use.

#### Setting up the meta data

This is where the bulk of the page’s customization comes in.

![][08]

Use the icons on the right of the screen to navigate to the meta section.

![][09]

There are a lot of fields here, and most of them are mandatory. Generally they are explained on the meta panel, but the amount of context can be limited. 

- `design`: this is where you specify the design you chose earlier.
- `headline`: equivalent to the very large text on the design samples
- `petition_title`: this is the Petition Title you copied from Action Network earlier
- `petition_copy`: the text you wish to see inside the petition box. probably the text you would, theoretically at least, be sending to the petition target. can be formatted using Markdown.
- `petition_slug`: The slug you copied earlier from Action Network
- `opt_in`: Do you want to give visitors the option to opt-out? Don’t check this box.
- `additional_fields`: if, when creating the petition in Action Network. you chose to use additional form fields, add their names here.
- `required_fields`: only pay attention here if any of your additional fields are required in order to submit the form.
- `target_country`: the default value of this _should_ be `US`. Sometimes Prose acts funny about that though. Make sure this is set to the country relevant to this petition.
- `search_description`: description of the page that will show up on a search engine beneath the title.
- `tweet`: if someone chooses to tweet this page, What’s the tweet text? Note: our username and a link to this page will automatically be appending, leaving you with 116 characters.
- `social_title`: if the title of this page in previews on Facebook and twitter should be different from the title at the top of the window & search engines.
- `social_description`: the description on social if different from search engines.
- `share_image`: the image to be used by twitter and Facebook.
- `share_image_dims`: Facebook recommends a minimum of 1200px x 630px. Giving them precise numbers decreases load time.
- `default_donation_amount`: in the upper right corner of the screen, there’s a donate link. The default amount is $5. If you wish to change it, feel free.
- `default_donation_frequency`: if you change this, be sure to test it—the sky is *not* the limit thanks to limitations of Stripe’s subscription model.

#### Adding content

After closing the meta panel and returning to the edit view, it’s time to add your page content. Don’t forget you have [`{% readmore %}{% endreadmore %}`](../%22readmore%22-tag), [`{% embed_video %}`](../%22embed_video%22-tag) and [`{% snapshot %}`](../%22snapshot%22-tag) custom tags at your disposal.

#### Caveats and "gotcha"s

- You must not alter the petition title once this is set up.  If it’s *absolutely* imperative…
    - Copy title and update in the meta panel of Prose for the petition in question
    - _If_ the slug has changed, be sure to update in Prose meta.


[00]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/create-a-petition.png
[01]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/manage-petition.png
[02]: https://github.com/katro16/
[03]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/white-two-column.png
[04]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/snowden-header.png
[05]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/obamas-header.png
[06]: https://prose.io/fightforthefuture/fightforthefuture.github.io/
[07]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/petition-prose-title.png
[08]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/petition-prose-options.png
[09]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/petition-prose-meta.png