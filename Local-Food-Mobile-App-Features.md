# Features of the Local Food Mobile App

## Who are the users of the Local Food Mobile App?

There will be four types of users of the Local Food Mobile App:

1. **End User** - End Users will use the App to find food. Most users will be End Users and they may be anonymous or create an account to enable social network-like features within the App (pending support for such a feature).
2. **Vendor** - Vendors are users with a primary role of distributing _local food_ (see [intro page of wiki](Introducing-the-Local-Food-Mobile-App) for definition) either directly to those who will consume it or to intermediaries (stores, restaurants, etc.).
3. **Producer** - Producers are users with a primary role of producing--growing or raising--local food whatever its scale (commercial, community, etc.) and whatever type of food it is--plant, fungi, or animal-derived (meat, dairy, honey, etc.).
4. **Administrator** - A "master" Administrator will have access to everything (manage all users and data) and "limited" administrators will have access to various management functions. Few Administrator users will exist.

Aside from anonymous End Users all other users will require a login account. Single factor authentication will be the norm, but optional two factor authentication would enhance security for those who desire it. Ideally End Users would have an option to login via third parties (Facebook, Twitter, Google, etc.) the way many other apps and web sites allow. This would encourage participation because many people would rather not have yet another login to keep track of. The "social plugin" for End Users might be built around an existing online communications platform, perhaps one like [Discourse](https://try.discourse.org).

## What data will be collected from each user?

### End Users

The App will be built to collect unique data about each adult End User anonymously, whether each user's identity is entirely anonymous or if they sign-up for the social features of the App. However, many people likely use multiple devices or migrate from one device to another (upgrades or other replacements). As such each user's info may be lost over time _or_ there is the possibility for duplicate information. To mitigate this problem ideally each user would receive a "token" (a unique ID) upon first launch of the App that would tie the information collected via the App to them specifically. This token likely would be a unique QR code image generated from a unique text string. The unique text string could be something like the two digit day of their birth and answers to three different questions. Suggestion questions to generate a unique string of characters are:

* Birth day of the month (not month or year of birth day)
* Name of favorite color or sound
* Name of favorite place
* First name of best friend or favorite relative, pet, or famous person

If an End User chooses to supply their email address upon setting up the App, it will **not** be kept and used to subscribe them to any marketing or other communications. Whatever information the user supplies will generate a QR code that will be available via the App (allow them to save it to their phone) and if they supply their email address the QR code also will be sent via email (send QR code as an attachment) as a sort of backup. We will **not** store their email address unless they subscribe separately to email communications and their email address will **not** be tied to their unique QR code/identifying information. In other words, no data collected via the Local Food Mobile App will be associated with their email address because it will not be stored in the Local Food Mobile App database. The "social plugin" might store/use End Users' email address as needed and any user also can subscribe to or unsubscribe from other communications (such as newsletter or marketing emails) separately, possibly via a separate section of the App.

As mentioned previously, information will be collected from adults (age 18 and over) only. As such the question asked upon first launch of the App will be, "Are you 18 years of age or older?" If the answer is "no" (two options: yes or no) then no more data will be collected about the user. If the answer is "yes" then the first follow-up question will be, "Are you a resident of [region]?" In this question "[region]" is the specific region the App services. It could be a city, county, or other region but it must be clear to the End User what the region is. A map image to show the region might even be shown. If the answer is "no" then someone is assumed to be a visitor but if the response is "yes" then the final initial follow-up question will request a zip code or other regional code (zip codes are in the United States).