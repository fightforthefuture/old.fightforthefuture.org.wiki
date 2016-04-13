Thanks to [Prose.io][10], we have the ability to keep our petitions here on fightforthefuture.org, instead of being limited to Action Network. While this does require a tiny bit more work, ultimately it’s worth it for several reasons:

1. It gives us control over the url, which gives us a more professional, legitimate appearance.
2. It gives us the ability to fully implement Vasjen’s designs without restriction.
3. We own the data. This allows us to send sign ups to both Mothership *and* Action Network. From a more zoomed-out view, it means if we ever decide to move on from Action Network, we won’t lose all the contact information we obtained in the time we were with AN.

[10]: https://prose.io/

### Step 0: Understanding Action Network/Prose.io Link

In order to successfully create a petition campaign, there are two major steps. The first is to create a new petition in Action Network. These instructions will direct that certain fields be noted for future use. When you generate the page content around the petition in Prose, those fields will be used to link up the petition page to its source in Action Network.

### Step 1: Creating the petition in Action Network

To host a petition on fightforthefuture.org, you must first create it in Action Network.

![][00]

_You can find this view by hovering or clicking on the “Start Organizing” menu and choosing “Create a petition”_

While creating your petition, make sure to take note of the following items:

- The exact title of your petition
- Any additional form fields you choose, such as Name, Street Address, City, or Comments. (default fields are email address and ZIP/postal code)

### Step 1.5: Managing your after-action steps.

Once your petition is published, you’ll want to check out the “manage” page. A link to it will be emailed to you, but in case you don’t have that on hand, the URL is https://actionnetwork.org/petitions/[YOUR-PETITION-SLUG]/manage.

![][01]
_the “manage petition” view in Action Network_

On the manage page, you can assign tags to action-takers. There will be a pre-populated list, which is identical to the list available in Prose. You’ll want to make a note of which tags you choose for Prose.

On the “Sharing” tab of the Manage Petition page, at the very bottom, is a field to change the default direct link to the petition.

![](https://snaps.akibraun.com/gptpu.png)
_the bottom of the options on the “sharing” tab of the manage petition page_

It is **vital** that you change this to your fightforthefuture.org URL so the auto-responding email directs signers back to the original page. It is **strongly recommended** that you edit each aspect of auto-response and sharing. That includes the response email, suggested tweet, and Facebook share content. (you’ll be needing the latter two a bit later so may as well update them here.)


### Step 2: Creating the petition at fightforthefuture.org

Now that your petition is ready to receive data in Action Network, it’s time to create the page that people will visit on fightforthefuture.org.

#### Choosing a template

There are three new beautiful templates to choose from, thanks to designs by [Vasjen Katro][02]. It’s a good idea to decide which you are going to use, so you have an idea of what the page you’re creating is going to look like. You can read descriptions and see previews of each on the [[Petition template styles]] page.

#### Getting started on [Prose.io][06]

***

**FIRST VISIT PROSE.IO AND CLICK AUTHORIZE ON GITHUB. DO THAT FIRST. EVERY TIME. OR YOU'LL LOSE ALL YOUR WORK.**

(sorry to yell, but I don't want you to lose your work.)

***

To create a new page on fightforthefuture.org, visit `http://prose.io/#fightforthefuture/fightforthefuture.github.io/new/production/site/_petitions/YEAR`. For example, if it’s 2016, the url will be <http://prose.io/#fightforthefuture/fightforthefuture.github.io/new/production/site/_petitions/2016/>.

You will be presented with a screen that looks like this: ![][07]. First thing’s first: choosing a url. **Replace the portion that’s highlighted in the screenshot above with the slug you wish to use**.

#### Setting up the metadata

This is where the bulk of the page’s customization comes in.

![][08]

Use the icons on the right of the screen to navigate to the meta section.

![][09]

I know, I know. There are a lot of fields here. Generally they are explained on the meta panel, but the amount of context can be limited.

- `Template`: this is where you specify the design you chose earlier.
- `Petition title`: This is the title you copied from Action Network earlier. It will render as the headline of the petition form box, except in the “Blue one column” template, in which it does not render at all. ([sample screenshot](https://snaps.akibraun.com/w9u6p.png))
- `Action Network slug`: The slug you copied earlier from Action Network after you published your petition.
- `Action Network tags`: Choose from the list each tag which will be assigned to everyone who signs the petition.
- `Page headline`: Equivalent to the **very** large text on the design samples. This is the main headline across the hero section of the page. ([sample screenshot](https://snaps.akibraun.com/w9u6p.png))
- `Petition copy`: The text you wish to see inside the petition box. Probably the text you would, theoretically at least, be sending to the petition target. Expects text formatted using Markdown. (or unformatted text) ([sample screenshot](https://snaps.akibraun.com/w9u6p.png))
- `Opt-in required`: Not recommended. Eliminates the option for visitors to opt out of emails.
- `Additional form fields`: Select from the list any form fields you desire to be present beyond email address & ZIP/postal code.
- `Required fields`: If you chose any of the additional form fields, and want them to be required, select them here.
- `Default country`: Usually US. Make sure this is set to the country relevant to this petition.
- `Search engine description`: A description of the page that will show up on a search engine beneath the title.
- `Tweet text`: If someone wishes to tweet this page, what do you want the Twitter pop-up (sample tweet) to say? The tweet text will automatically include the url to the shared page, which leaves you with 116 characters. This does not automatically include an image, but it **does** generate a Twitter card using the same image you’re using for Facebook.
- `Social media title`: Title used on Facebook shares and in the Twitter card.
- `Social media description`: the description on social if different from search engines.
- `Share image`: the path to the image to be used by twitter and Facebook. Upload via [github](https://github.com/fightforthefuture/fightforthefuture.github.io/upload/production/img) or using the image upload button on the Prose interface.
- `Share image dimensions`: Facebook recommends a minimum size of 1200px x 630px. Giving them precise numbers decreases load time.   Should be entered as `1200 x 630`, with one space between the `x` and each number.

#### Adding content

After closing the meta panel and returning to the edit view, it’s time to add your page content. Don’t forget you have [`{% readmore %}{% endreadmore %}`](../%22readmore%22-tag), [`{% embed_video %}`](../%22embed_video%22-tag) and [`{% snapshot %}`](../%22snapshot%22-tag) custom tags at your disposal.

#### Demo pages

If you’re the type to learn by example, you can see a demo page of each template type.

- Blue one column [[prose](http://prose.io/#fightforthefuture/fightforthefuture.github.io/edit/production/site/_petitions/demo/blue-one-column.md)] | [[compiled](https://www.fightforthefuture.org/demo/blue-one-column)]
- Blue two column [[prose](http://prose.io/#fightforthefuture/fightforthefuture.github.io/edit/production/site/_petitions/demo/blue-two-column.md)] | [[compiled](https://www.fightforthefuture.org/demo/blue-two-column)]
- White two column [[prose](http://prose.io/#fightforthefuture/fightforthefuture.github.io/edit/production/site/_petitions/demo/white-two-column.md)] | [[compiled](https://www.fightforthefuture.org/demo/white-two-column)]


#### Caveats and "gotcha"s

- Just as in the previous CMS, petition titles must be unique. If it’s not unique, you will not get a warning—we’ll just lose data.
- You must not alter the petition title once this is set up.  If it’s *absolutely* imperative…
    - Copy title and update in the meta panel of Prose for the petition in question
    - _If_ the slug has changed, be sure to update in Prose meta.
- It takes about 2½ minutes for changes to be live after they are saved. You can watch your changes build and deploy at <https://travis-ci.org/fightforthefuture/fightforthefuture.github.io/>.


[00]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/img/documentation/create-a-petition.png
[01]: https://snaps.akibraun.com/6up2f.png
[02]: https://github.com/katro16/
[03]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/img/documentation/white-two-column.png
[04]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/img/documentation/snowden-header.png
[05]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/img/documentation/obamas-header.png
[06]: https://prose.io/fightforthefuture/fightforthefuture.github.io/
[07]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/img/documentation/petition-prose-title.png
[08]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/img/documentation/petition-prose-options.png
[09]: https://snaps.akibraun.com/prose-meta.png