## Matrix

The internal communications within Naomod are managed using the [Matrix open protocol](https://matrix.org/).

When you arrive in the team, please join the Naomod public Matrix room: [`#naomodpublic:tedomum.fr`](https://matrix.to/#/#naomodpublic:tedomum.fr). Say hi, and from there, one permanent member of NaoMod will add you to the private full NaoMod matrix space, and you will be able to join all our rooms.

- **If you already have a Matrix account**, this should be easy for you.
- **If you do not have a Matrix account**, read first the text below!

---

Compared to other instant messaging solutions (such as Slack, Discord or Mattermost), one novel aspect of the Matrix protocol is that it is fully decentralized: there are many Matrix providers — called Matrix _homeservers_ — available over the internet, and people using different homeservers can communicate together seemlessly — exactly the same as email, which allows someone using the `@univ-nantes.fr` email provider to communicate with someone using the `@imt-atlantique.fr` or `@gmail.com` email provider.

Since our employers (Nantes Université or IMT-A) do not provide Matrix homeservers for us to use, NaoMod members will each have to create an account on some existing Matrix homeserver available over the Internet. There is a large number of existing homeservers, from many different countries/organizations.

For instance:
- The biggest Matrix homeserver is the one hosted by the Matrix foundation, and is simply named "**matrix.org**". It works well, even though it is currently a little overloaded with people. You can use it if you don't want to think too much about it, it should work fine.
- Among permanent members, many of us chose to use the Matrix homeserver of [TeDomum](https://tedomum.net/), a French non-profit. If you wish to do the same, you have to ask for an invitation. As the invitation-based system is new, the exact process is not clear as of today.
- You can also pick any homeserver you prefer, see for instance [this list](https://joinmatrix.org/servers/).

Once you have chosen a Matrix homeserver, you need to use a Matrix client (playing the same role as an email client in the case of email). The "flagship" Matrix client is called [Element](https://element.io/), and is available in several flavors (web, desktop, mobile). We are all using Element among permanent members currently, but you can look at [this page if you are curious about other alternative matrix clients]( https://matrix.org/clients/)

For example, you can start Element in a web browser by going at [this address](https://app.element.io/). Then, when you sign in or when you create an account, you have to specify the Matrix homeserver you are using (same as typing the IMAP server of your email provider in an email client). For example if using the "matrix.org" homeserver, you can type `https://matrix.org/`, or if you are using TeDomum, you can type `https://tedomum.fr/`.

### tedomum.net → tedomum.fr migration (08/2025)

Dear Naomoders, very important changes are ongoing in the main account providers we are currently using for Matrix (Element) messaging. ⚠️ _Please read carefully_ ⚠️.

First and foremost, **the tedomum.net Matrix homeserver that many of us are using for accounts will be shutting down on november 30,** and will be replaced by a new Matrix homeserver with domain **tedomum.fr**. This is (briefly) explained in [this blog post of the TeDomum team](https://write.tedomum.net/tedomum/evolution-majeure-de-nos-services-matrix) (in French), where they mention difficulties to manage large amount of users due to spam robots. From this difficult situation, their choice is to "start over" with a brand new homeserver with stricter quotas, and that can only be joined with an invitation (or for any human who already had a tedomum.net account).

Naomod members impacted by this change: Dalila, Erwan, Gerson, Henri, Hiba, Hugo, Jean-Marie, Théo, Yasmina 

While not impossible, there is unfortunately no fully automated way to migrate your account from the old homeserver to the new one. The TeDomum admin group has published [a short step-by-step guide to migrate to the new server](https://write.tedomum.net/tedomum/migrer-son-compte-matrix-vers-tedomum-fr) (in French). I have tested the process and it works, but the more rooms you want to keep, to more painful and time-consuming it is…

Here is a rough translation of the step-by-step process, with Naomod-specific instructions plus a few tips of my own:

1. Cleanup your current tedomum.net account: leave all rooms you don't want to keep in the new homeserver. I recommend you open options → « Sidebar » → tick « Display all rooms ». This makes it easier to not forget any room.

2. Export your encryption keys from the options (« Encryption » → « Export keys »). Be careful to write down the passphrase you use for your exported file.

3. Ask a new tedomum.fr account to TeDomum admins. You can use [this web tool](https://aide.tedomum.net/) to start a discussion with an admin, just enter your name and press "OK". They will most likely ask you the user ID of your current tedomum.net Matrix account.

4. Once you have your new tedomum.fr account, DO NOT DISCONNECT YOUR OLD TEDOMUM.NET ACCOUNT YET! Keep it open in an existing tab or in the desktop app, and open https://element.tedomum.fr/ in a _new tab_ in your browser, and login there using your NEW tedomum.fr account. You should at this point have two separate Element apps open on your computer, one with your OLD tedomum.net account, and a second with your NEW tedomum.fr account.

5. With your NEW tedomum.fr account, import the encryption keys you had previously exported using the options (« Encryption » → « Export keys »). You will need the passphrase you specified during the export step.

6. With your NEW tedomum.fr account, join the _Naomod public room_ (#naomod:tedomum.fr), and send a message there to ask to join the _Naomod Space_. Once you receive the invitation, accept it before continuing. If you are a Naomod permanent member, also ask to join the _Naomod Permanents Space_, and accept the invitation before continuing.

7. With your OLD tedomum.net account, go through _each_ of your open rooms, and do the following:
  1. Invite your NEW tedomum.fr account in the room. If you do not have rights to invite your NEW account, ask a room admin.
  2. With your NEW tedomum.fr account, accept the invitation (in second Element window)
  3. With your NEW tedomum.fr account, look at the message history in the room:
    - If you see messages, it means the room settings allow new accounts to read the history, which means you are fine 
    - If don't see any messages, this means the room settings does not allow you to access history from your NEW account. If you wish to store the message history for keepsakes, you can access the room with your OLD tedomum.net account, open the given room settings, and use the provided _Export_ action to obtain an HTML read-only version you can save where you want.
  4. With your OLD tedomum.net account, if you were _Administrator_ of the given room, set your NEW tedomum.fr account as _Administrator_.
  5. With your OLD tedomum.net account, leave the room (leaving only the NEW account in the room)
  
8. With your NEW tedomum.fr account, double-check that everything is OK. You should have an OLD tedomum.net account with zero rooms, and a NEW tedomum.fr account with all your previous rooms − some with history available, some without.
  
8. Disconnect your OLD tedomum.net account from all devices/clients you were using. 

9. Connect your NEW tedomum.fr account on all devices/clients you need. When asked, perform the account verification with "_another device_" and use the browser tab with your NEW tedomum.fr account to achieve the validation. This is important to make sure to replicate all your encryption keys and all your devices.

Good luck and don't forget any step!


## Mailing lists

- NaoMod Mailing List: ls2n-naomod@univ-nantes.fr
- NaoMod permanent-members only mailing list: naomod-per@univ-nantes.fr