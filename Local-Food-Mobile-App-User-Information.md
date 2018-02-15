# Who are the users of the App?

There will be four types of users of the Local Food Mobile App:

1. **End User** ("Food Seeker") - End Users will use the App to find food. Most users will be End Users and they may be anonymous or create an account to enable social network-like features within the App (pending support for such a feature).
2. **Vendor** ("Food Traders") - Vendors are users with a primary role of distributing _local food_ (see [intro page of wiki](Introducing-the-Local-Food-Mobile-App) for definition) either directly to those who will consume it or to intermediaries (stores, restaurants, etc.).
3. **Producer** ("Food Producers") - Producers are users with a primary role of producing--growing or raising--local food whatever its scale (commercial, community, etc.) and whatever type of food it is--plant, fungi, or animal-derived (meat, dairy, honey, etc.).
4. **Administrator** - A "master" Administrator will have access to everything (manage all users and data) and "limited" administrators will have access to various management functions. Few Administrator users will exist.

Aside from anonymous End Users all other users will require a login account. Single factor authentication will be the norm, but optional two factor authentication would enhance security for those who desire it. Ideally End Users would have an option to login via third parties (Facebook, Twitter, Google, etc.) the way many other apps and web sites allow. This would encourage participation because many people would rather not have yet another login to keep track of. The "social plugin" for End Users might be built around an existing online communications platform, perhaps one like [Discourse](https://try.discourse.org).

# How will the users interact with the App?

The default mode of the App will be for End Users who wish to find local food. Within the App settings are planned a couple of toggles relating to different user modes. The first toggle is a "Quick Mode Switch" toggle which would turn on and off a "User Mode" toggle available in the main menu (versus the settings sub menu) and a "User Mode" toggle within the settings sub-menu. The "User Mode" toggle--no matter where it's accessed from in the app--will allow the user to easily switch between user modes. The user modes correspond to the types of users described previously, but are named differently: the "End User" is described as "Food Seeker", the "Vendor" is described as "Food Distributor", and the "Producer" is described as a "Food Producer". The "Administrator" user mode will be a "hidden" feature that gets activated through a special sequence of events that is at this time not defined (perhaps similar to how its possible to enable Developer Options on Android phones). Maybe it would be enabling and disabling the "Quick Mode Switch" toggle a few times quickly in sequence. 

## End Users

The App will be built to collect unique data about each adult End User anonymously, whether each user's identity is entirely anonymous or if they sign-up for the social features of the App. However, many people likely use multiple devices or migrate from one device to another (upgrades or other replacements). As such each user's info may be lost over time _or_ there is the possibility for duplicate or inaccurate information. To mitigate this problem each user should receive a "token" (a unique ID) upon first launch of the App that would tie the information collected via the App to them specifically. This token likely would be a unique QR code image generated from a unique text string. The unique text string could be something like the two digit day of their birth and answers to three different questions. Suggestion questions to generate a unique string of characters are:

* Birth day of the month (not month or year of birth day)
* Name of favorite color or sound
* Name of favorite place
* First name of best friend or favorite relative, pet, or famous person

Whatever information the user supplies will generate a QR code that will be available via the App (allow them to save it to their phone) and if they supply their email address the QR code also will be sent via email (send QR code as an attachment) as a backup for the user. However, their email address will **not** be stored unless they subscribe separately to email communications **nor** will their email address be tied to their unique QR code/identifying information. No data collected via the Local Food Mobile App will be associated with their email address because it will not be stored in the Local Food Mobile App database. The "social plugin" might store/use End Users' email address as needed and any user also can subscribe to or unsubscribe from other communications (such as newsletter or marketing emails) separately, possibly via a separate section of the App.

As mentioned previously, information will be collected from adults (age 18 and over) only. The App will ask each user their age and if they respond as under 18 the App will not ask any more questions. Instead the App simply will thank them for using it. If the user is 18 or over then the the app will ask, "Do you live in [region]?" In this question "[region]" is the specific region the App managers are most concerned about. It could be a city, county, or other region but it must be clear to the End User what the region is. A map image to show the region could be displayed. If the answer is "no" then someone is assumed to be a visitor, but if the response is "yes" then the final initial follow-up question will ask which zip code (in the United States) or other regional code the user lives in. The app will allow the users to choose how often they receive notifications, whether they are audible notifications, and ask the End User other questions periodically that are related to local food and their eating and exercise habits. The questions will get users thinking more about their health and personal choices and enable the App managing organization to collect helpful information about the End Users.

## Vendors

When switched into Vendor ("Food Distributor") mode, food distributors will be able to create an account or login to their account and manage their account and other information within the App.

## Producers

As with the Vendor mode, the Producer ("Food Producer") mode will enable Producers to create an account or login to their account and manage their account and other information within the App.

## Administrators

Administrator mode will enable Administrators login to their account, manage their own and others' accounts,  and manage nearly all other information within the App. As mentioned at the beginning of this document, a "master" Administrator will have access to everything (manage all users and data) and "limited" administrators will have access to various management functions within the App. Such functions will include such things as approving and suspending Vendor and Producer accounts and information within the App, editing Vendor and Producer information within the App, and updating the Calendar and other sections of the App.