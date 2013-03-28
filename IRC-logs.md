## 2013-03-27


	[22:06] <back2dos> ok, well Nicolas is basically ok with the idea of disecting the project
	[22:06] <back2dos> so we can put all the bells and whistels we want into the site
	[22:06] <back2dos> which is the most important thing right now
	[22:07] <jayoneil> so the website (and API?) is split from the command line tool?
	[22:07] <back2dos> exactly
	[22:07] <back2dos> well, the way I see it the website will have to also host the legacy remoting endpoint
	[22:08] <back2dos> unless somebody is keen on configuring the apache (or whatever) to route the request based on the presence of a haxe remoting header ;)
	[22:08] <back2dos> in essence, Nicolas said that only the client must compile without dependencies, because the rest can then be installed manually
	[22:09] <jayoneil> okay, so the tool to submit/update libraries can also be separated?
	[22:09] <back2dos> although I think we'd make everyone's life easier if the remoting server also worked without dependencies ... and I don't see why it shouldn't
	[22:09] <back2dos> in essence, yes
	[22:09] <Dr_Emann> I think we might want to do that, to keep as clear of a distinction as possible. I'd love to be able to run a local haxelib server without having to worry about the legacy stuff.
	[22:10] <back2dos> ok, if anyone sees a way to keep the legacy stuff run at the exact same endpoint while being compiled separately, that would be the preferred solution I think
	[22:11] <jayoneil> I will look into it.  I think it should be pretty do-able
	[22:11] <back2dos> I've just checked it ... there's still some issue with haxelib search, but I think I understand the problem
	[22:11] <TheHippo> it is possible route route old clients to another endpoint if headers are somehow distinct... there is definitly an apache module for that...
	[22:12] <back2dos> yes, I thought so ... but I hate fiddling with Apache ;)
	[22:12] <jayoneil> Leave the existing Site.hx in place, compiled to index.n - and the remoting for the old server still runs from there
	[22:12] <jayoneil> But if someone is looking for a new site, or the new end API end-point, redirect to index2.n
	[22:12] <back2dos> btw.: does anybody know why `LIKE "%x%"` matches every string? Is that an SQLite oddity?
	[22:12] <AndyLi> but what will be the new protocol? not using haxe remoting anymore?
	[22:13] <back2dos> we are
	[22:13] <jayoneil> that way we don't have to think about apache :)  Might not be the most efficient
	[22:13] <back2dos> but haxe remoting sets some kind of header AFAIK
	[22:13] == jdonaldson [~Adium@24.22.82.242] has joined #haxelib
	[22:13] <jayoneil> it does
	[22:14] <Dr_Emann> As far as i know, that should work , as long as you're actually using single quotes, not double quotes for the like.
	[22:14] <jayoneil> it sets: X-Haxe-Remoting	1
	[22:14] <back2dos> ok, cool
	[22:14] <back2dos> so, ok, if somebody with a hand for apache could do that, that would be great
	[22:15] <jayoneil> You could do it from inside haxe if not.  
	[22:15] <TheHippo> for the new client we could add an additional header for the remoting requests...
	[22:15] <jayoneil> Still compiled separately, if you're interested
	[22:16] <back2dos> well, I think it'd be best
	[22:17] <back2dos> if we could just put the legacy thing on the server and never touch it again ... ever ...
	[22:17] <jayoneil> best to do it in apache?  I don't know how yet, but I'm happy to look into it
	[22:17] <TheHippo> just to clarify our restictions:
	[22:17] <TheHippo> * endpoint should be working with old clients
	[22:17] <TheHippo> * the haxelib tools should be compiled without any extra library
	[22:18] <back2dos> yep
	[22:18] <back2dos> the client can then update it self
	[22:18] <back2dos> for fancy stuff
	[22:18] <jayoneil> with mod-rewrite: RewriteCond %{HTTP:HTTP_X_SOMEHEADER}
	[22:18] <TheHippo> how about the command line plugins?
	[22:19] <back2dos> well, Nicolas had some restrictions but liked the idea
	[22:19] <TheHippo> exactly @jayoneil
	[22:19] <Dr_Emann> Btw, back2dos, just checked, and "LIKE '%x%'" works properly in sqlite3
	[22:19] <jayoneil> Okay, I put my hand up to figure out the redirect / legacy API solution
	[22:19] <back2dos> great, thans
	[22:19] <back2dos> thanks*
	[22:20] <back2dos> at this stage, I wouldn't worry too much about that though ... I think we best just implement all the commands we need ... if there's enough of them it might naturally create enough pressure towards a plugin solution
	[22:21] <back2dos> I think this is relatively easy to do afterwards, if the code is structured
	[22:21] <jayoneil> Agreed
	[22:21] <back2dos> so ok, Jason will figure out the legacy stuff
	[22:22] <back2dos> so we can basically start merging in the pulling requests
	[22:22] <TheHippo> yes... restructuring the code should be our first task... most classes are quite big...
	[22:22] == YellowAfterlife [~yal.cc@93-127-100-176.static.vega-ua.net] has left #haxelib []
	[22:22] <back2dos> thruth be told, I didn't have much time to review them in detail
	[22:23] <back2dos> I think something we'll have to do quite soon is to adjust the db for semver
	[22:23] <delahee> Mt legacy code tend too be ugly ;)
	[22:24] <back2dos> and do all that stuff
	[22:24] <jayoneil> Yeah I think that getting semver support in will be pretty urgent - it's part of the base of the most core functionality, so smart to sort it out first
	[22:25] <TheHippo> i think there is no harm do clean up the legacy code as long it does not break anything... this also help understand how things currently work...
	[22:25] <back2dos> true
	[22:26] <back2dos> although if all works well, we could actually just compile the old haxelib server and use that for legacy support ;)
	[22:26] <back2dos> ok, so semver is the next thing on the list
	[22:26] <Dr_Emann> Do we want to include the haxe version as well in projects? It would save us from some trouble when this comes around again for haxe 4.0
	[22:27] <TheHippo> just btw: i don't know how comfortable everybody with git is... i find this very helpfull "Checkout github pull requests locally" (https://gist.github.com/piscisaureus/3342247)
	[22:27] <back2dos> I'm not at all, but you know that ;)
	[22:27] <back2dos> Yes, haxe version seems like a good idea
	[22:27] <back2dos> I was thinking we might simply reserve "haxe" as a haxelib project name
	[22:28] <delahee> +1
	[22:28] <jayoneil> yes.  Did Nicolas say anything about haxe using semver (or similar) versioning?
	[22:28] <jayoneil> +1 for reserving "haxe" as a name
	[22:28] <delahee> Would ease nme ver switching for instance
	[22:28] <back2dos> at some point we might also build in functionality for haxelib update haxe:3.2.1
	[22:29] <back2dos> or whatever
	[22:29] <back2dos> but reserving it and using it to at least describe haxe version dependency is a good first step I think
	[22:29] <jayoneil> that would be nice in future :)  Especially for those of us not on Windows haha
	[22:29] <back2dos> ^^
	[22:30] <Dr_Emann> Where should we be writing this down? I made a new github issuse for the legacy seperation, but this seems to small for its own issue.
	[22:30] <jayoneil> so will the haxe compiler use the same versioning scheme we settle on?
	[22:30] <back2dos> also, I've got some exciting news ... not relevant now immediately, but hopefully soon
	[22:30] <delahee> No info here
	[22:31] <back2dos> @Dr_Emann: Just open issues as you wish. I will go over the log anyway. We can still merge duplicate issues ;)
	[22:31] <back2dos> as for Haxe version, semver really imposes a lot of restrictions if you think about it
	[22:31] <back2dos> I'm not sure we really, really want that, but we will be having exact version dependency ;)
	[22:32] <back2dos> so you can always say =3.2.1
	[22:32] <jayoneil> okay, cool
	[22:33] <delahee> Seeing how many 'whoops forgot to increment version' we had   i am unoptimist
	[22:33] <delahee> Why not try...
	[22:33] <back2dos> also - although it might cause confusion - we can also version haxe differently on haxelib
	[22:33] <back2dos> if that solves any problems
	[22:34] <back2dos> ok, so 2 things on the immediate agenda:
	[22:34] <delahee> Looks like a good idea
	[22:34] <TheHippo> okay... another question... will there be any db reset with the new version.. as in we keep 2 databases.. one legacy and one for all the new stuff? and active lib will resubmitted sooner or later...
	[22:34] <back2dos> 1. check out server routing - ideally tell us that we can just use the old index.n
	[22:35] <jayoneil> @TheHippo: I think that is the plan
	[22:35] <jayoneil> old db stays there, new db starts fresh
	[22:35] <back2dos> 2. redesign db for semver
	[22:35] <back2dos> exactly
	[22:35] <back2dos> we're also going to pass to MySQL
	[22:36] <TheHippo> that's good.. so we could implement some basic security features like password hashing :-D
	[22:36] <back2dos> (in the presence of a config, or SQLite otherwise - for local servers for example)
	[22:36] <back2dos> I think passwords are hashed on the client side
	[22:36] <jayoneil> the transition sqlite to mysql is dead easy if you stick to SPOD and no custom queries
	[22:36] <back2dos> yup
	[22:36] <back2dos> nothing I'm really worried about
	[22:37] <jayoneil> haha well I have a PBKDF2 class if you really care about hashing.  It's designed to be inneficient!  haha
	[22:37] <jayoneil> as long as it's not plain text it'll hopefully be okay
	[22:37] <back2dos> so as for semver: do you guys think that minor.major.patch-tag is enough? Or do we need minor.major.patch-tag.tagnum?
	[22:38] <back2dos> please just comment on the respective issue and I can do that tomorrow
	[22:38] <jayoneil> I think minor.major.patch-tag is enough
	[22:38] <delahee> +1 Kiss
	[22:38] <TheHippo> what are allowed values for tag?
	[22:38] <TheHippo> any string?
	[22:39] <back2dos> only alpha, beta and rc, as those are well defined
	[22:39] <back2dos> at least that's my proposal
	[22:39] <jayoneil> and then you can have as many numbers as you want?
	[22:39] <back2dos> I elaborated on that on the semver tracker .. it's all linked
	[22:39] <jayoneil> so RC-3 or ALPHA-54 etc?
	[22:39] <TheHippo> i know... but i've forgotten.... :-D
	[22:39] <back2dos> well, basically I have argued it should be 1.0.0-alpha, 1.0.1-alpha
	[22:40] <Dr_Emann> If those are the only ones, then I'd say no tagnum. If you allow build, then you should allow the tag num.
	[22:40] <back2dos> because IMO it makes no sense to have an alpha for a patch
	[22:40] <TheHippo> +1 for tagnum....
	[22:40] <TheHippo> i think we can effort a optionally int...
	[22:40] <back2dos> yes, but the thing is it doesn't really make sense
	[22:40] == EzeQL_ [~EzeQL___@186.22.208.129] has joined #haxelib
	[22:40] <back2dos> anyway, that's a different question
	[22:41] <back2dos> we can discuss that later
	[22:41] <back2dos> more importantly, I have some exciting news (or so I think)
	[22:41] <jayoneil> do tell, I'm anxious to hear it :)
	[22:41] <TheHippo> :-D
	[22:41] <back2dos> there were suggestions to add community features to our site
	[22:42] <back2dos> ratings, comments and stuff
	[22:42] <jayoneil> hmm I do remember those discussions
	[22:42] <back2dos> I've asked the guys from ohloh.net whether we could build that stuff on top of their API
	[22:42] <back2dos> they sounded interested
	[22:43] <Dr_Emann> That is pretty cool.
	[22:43] <back2dos> I'm having a Skype talk with them tomorrow to iron out the details
	[22:43] <delahee> Nice
	[22:43] <back2dos> Nicolas was also ok with it
	[22:43] <jayoneil> I've never looked into their API.  Is it the same sort of stuff as their front facing website?
	[22:44] <back2dos> so we get all sort of statistics, but more importantly: we should get a lot more visibility
	[22:44] <back2dos> they have 250K registered users
	[22:44] <jayoneil> yeah wow
	[22:44] <back2dos> uhm, yeah, same stuff
	[22:44] <TheHippo> what exactly will oloh be used for?
	[22:44] <jayoneil> so all of our libs get submitted to their database and lines of code counted etc?
	[22:44] <TheHippo> comments or just some statistics?
	[22:45] <back2dos> I basically want to submit projects for tracking and then use them for reviews, ratings and i-use-this
	[22:45] == skial [~skial@92.21.172.0] has quit [Read error: Connection reset by peer]
	[22:45] <AndyLi> Do we have to share acc with them in someway? Using email address?
	[22:45] == skial [~skial@92.21.172.0] has joined #haxelib
	[22:45] <back2dos> and the fancy stats are basically just a nice side effect
	[22:45] <back2dos> don't know, will see that tomorrow
	[22:46] <back2dos> technically we could submit everything through one account, but ... we'll see
	[22:46] <AndyLi> it would be great if haxelib can be logged in with email btw, maybe accepting both userid and email
	[22:47] <TheHippo> statistics would be nice... for all other things i would prefer either a custom solution or an other webservice which has a reasonable amout of users... oloh is nice, but quite small...
	[22:47] <back2dos> 250K?
	[22:47] <back2dos> If there's anything bigger, I'm very interested
	[22:48] <delahee> For a dev comn its big
	[22:48] <TheHippo> AndyLi: that was planned as far as i know... also to maybe change your password or email address on the site...
	[22:48] <AndyLi> @TheHippo great
	[22:48] <back2dos> stackoverflow has 1.5M, so it's not orders of magnitude bigger ... and that's a Q&A site
	[22:49] <AndyLi> user base of disqus should be bigger?
	[22:49] <TheHippo> for discussion and comments I would go for disqus.com (alexa: rank 508) [in comparison oloh 26224]
	[22:49] <delahee> Side topic... Any hope we can have auto ver increment on commit by default am tired of archiving my haxelib locally for my fellow co workers.. ?
	[22:50] <back2dos> yes, but it's not developer centric
	[22:50] <skial> I did think about gravatar but not sure of user size
	[22:50] <jayoneil> yeah for comments disqus seems to be the biggest and easiest
	[22:50] <jayoneil> +1 for gravatar, most dev-type people will probably have one
	[22:51] <jayoneil> and gravatar doesn't require any special API.  You just hash the person's email address and stick it in an <img src=""> tag
	[22:51] <TheHippo> discus uses gravatar :-D
	[22:51] <skial> They also store profile info
	[22:51] <jayoneil> but I'm not opposed to ohloh if we don't have to sign up for separate accounts et
	[22:51] <jayoneil> etc
	[22:52] <back2dos> uhm ok, if you think that's better, why not ... I'm a little sceptic though
	[22:52] <back2dos> there's a conceptual difference between a comment and a review I think
	[22:52] <back2dos> I mean technically we could also post this stuff on facebook
	[22:53] <TheHippo> the oloh sign up requires 6 inputs where as discus has an input free login if you are registred with google or twitter...
	[22:53] <back2dos> well I am hoping we can simply have no signup
	[22:53] <TheHippo> i'm not sure about the rating stuff.... (related: http://xkcd.com/937/ ;-)
	[22:53] <TheHippo> i think a download counter (maybe in three categories: this week, this month, this year) and comment section are enought...
	[22:54] <back2dos> although that would preclude haxe.org acting as an openid server ... which would be cool in general ... might help with a stackoverlow integration
	[22:55] <back2dos> either way, if ohloh requires individual signup, I am definitely not interested
	[22:55] <back2dos> programmers are terribly lazy
	[22:55] <back2dos> ^^
	[22:55] <jayoneil> haha, very true
	[22:56] <back2dos> ok, anyway ... more details on that tomorrow
	[22:56] <TheHippo> i'd say hear them out tommorrow and then we discuss this somewhere else / another time... oh.. and thank for investing so much in this...
	[22:57] <back2dos> ;)
	[22:57] <back2dos> ok, there's one last thing to deal with: site design
	[22:57] <back2dos> I'm not going to be of any help in that area ^^
	[22:57] <jayoneil> yeah would be interested to see.  The review system (rating, headline, review) certainly has some advantages over disqus etc
	[22:57] <back2dos> but I think it would be important to organize this
	[22:58] <jayoneil> Site design... good idea :)
	[22:58] <back2dos> AFAIK on skial's branch there's a couple of commits already
	[22:58] <jayoneil> First question?  Can we use bootstrap?
	[22:58] <back2dos> yes
	[22:58] <jayoneil> Second question?  Can we use sass or less?
	[22:58] <TheHippo> +1 less... if we check in the compiled css i don't see any why not...
	[22:58] <back2dos> well I'd go with less as there is client side support
	[22:59] <jayoneil> I'm most familiar with bootstrap, and sass is my preferred pre-processor.  It's pretty damned easy to make a responsive design when you have those at your disposal
	[22:59] <back2dos> that's perfect for dev purposes and for production we deploy a compiled css
	[23:00] <back2dos> isn't bootstrap less based? :D
	[23:00] <jayoneil> ah I use sass and you just use "watch", but sure, less works too :)
	[23:00] <TheHippo> why sass when bootstrap is written less???
	[23:00] <jayoneil> yeah, but the ruby community often uses a sass port.  It seems sass has a bit better support in terms of open github issues etc too
	[23:00] <jayoneil> but I can see the appeal in client side compiling
	[23:01] <back2dos> I think that's quite important
	[23:01] <Dr_Emann> I'd rather not be have ruby as a dependancy.
	[23:01] <delahee> I may be a dummy but hss is out of the game ?
	[23:02] <Dr_Emann> Oh yea.. I always forget that exists..
	[23:02] <skial> I think someone ported bootstrap to sass, not sure how solid it is.
	[23:02] <back2dos> I like hss, but if bootstrap is less already, I don't see why we should use too many different things
	[23:02] <TheHippo> anyhow... I would agree to do the redesign if I get any kind of sample / draft... i'm fine with html and css but very bad when i comes to design..
	[23:02] <jayoneil> I feel like hss is a bit of "not invented here" syndrome...
	[23:02] <jayoneil> the bootstrap sass port is feature complete, I use it every day :)  But happy to use less
	[23:03] <jayoneil> @TheHippo - I think we just do it using bootstrap, get the layout working in terms of information design, and then just change colours, images and textures
	[23:04] <TheHippo> okay.. i'd like to briefly talk about the workflow...
	[23:04] <delahee> Can you explain the 'not invented here'  for my culture thx :)
	[23:04] == jayoneil [~jason@49.176.34.215] has quit [Read error: Connection reset by peer]
	[23:05] == jayoneil [~jason@49.176.34.215] has joined #haxelib
	[23:05] <back2dos> http://c2.com/cgi/wiki?NotInventedHere
	[23:05] <jayoneil> Sorry, got disconnected for a second
	[23:05] <TheHippo> jayoneil: you missed nothing...
	[23:05] <back2dos> sure, I've gut nothing to say on that subject, so you go ahead :D
	[23:06] <back2dos> when you're done I'd like to seal the deal on our exact versioning choices and then we're through
	[23:07] == jdonaldson [~Adium@24.22.82.242] has quit [Quit: Leaving.]
	[23:07] <jayoneil> @TheHippo, I'm in a similar boat to you.  Maybe we can collaborate on the site layout/template?  I think if we decide what info we want on each page and then just lay it out logically and put some nice navigation on it, we're 80% of the way there without even writing extra CSS
	[23:07] <jayoneil> we can work on that I think.
	[23:07] <jayoneil> Quick question before we move on
	[23:08] <delahee> @back2dos ok thx Lol :)
	[23:08] <jayoneil> Are we going to use erazor or anything similar for the site?  Or stick to htemplate?
	[23:08] <TheHippo> as far as I concerned we are done with restyling discussion... some one starts and the rest could join in..
	[23:09] <jayoneil> mostly agreed, except for the question about templating engines :)
	[23:09] <back2dos> whatever you are comfortable with ... I think erazor looks good but I personally find it sparsely documented
	[23:09] <jayoneil> yeah that is true
	[23:09] <back2dos> which probably doesn't matter once you're used to it ;)
	[23:10] <TheHippo> i'm fine with the currently template engine for this project... it isn't much html at all and everybody should understand the syntax of the htemplates...
	[23:10] <delahee> Dunno erazor templo still work like charm
	[23:10] <TheHippo> + we do not need another library for the site...
	[23:10] <jayoneil> Okay looks like people still love templo.  We can stick with it :)
	[23:11] <jayoneil> or whatever the current engine is.  I'm not even sure
	[23:11] <TheHippo> i don't care.. but it isn't an urgent matter for me to change current system..
	[23:11] <back2dos> I actually use haxe templates regularly. It's very lightweight and easily modifiable. It takes some 20 lines to add support for autoloading and nested templates
	[23:12] <jayoneil> yeah okay, stick with it then
	[23:13] <back2dos> works like a charm when collaborating with web designers :)
	[23:13] <jayoneil> and lightweight will be good once we become bigger than ruby
	[23:13] <back2dos> well, it's not particularly fast, but I wouldn't worry about that just yet
	[23:14] <back2dos> AFAIK temploc is a true superset so we can always speed things up
	[23:14] <TheHippo> yep... if performance becomes a problem we would do that...
	[23:14] <jayoneil> So that's settled
	[23:14] <jayoneil> Versioning details?
	[23:15] <jayoneil> is that all that's left to discuss?
	[23:15] <back2dos> I've got a few other things, but I'll just put them on the tracker
	[23:15] == jdonaldson [~Adium@24.22.82.242] has joined #haxelib
	[23:15] <back2dos> uhm, yes, versioning
	[23:16] == jonasmalacofilho [bd786ac1@gateway/web/freenode/ip.189.120.106.193] has joined #haxelib
	[23:16] <back2dos> well, my basic stance on that was this: https://github.com/mojombo/semver/issues/82
	[23:17] <back2dos> I think the only time when a prerelease makes sense is upon minor/major update, so I would in fact use the patch counter to version pre-releases
	[23:17] <delahee> For the record just had a look at less   css and i have hard time finding it better than hss :) sorry for side tracking
	[23:17] <TheHippo> i don't know... i could happen and actually does happen sometimes that after your first RC isn't that clean as you like and then you need a second one...
	[23:17] <back2dos> I simply think that otherwise 2.3.7-alpha has no real meaning
	[23:18] <back2dos> yes, then you go 3.0.1-rc
	[23:18] <Dr_Emann> I'm not so sure about that. Sure, 2.3.7.alpha has no meaning. but 3.0.0.alpha does.
	[23:18] <Dr_Emann> It's no longer in the 2.x line.
	[23:18] <back2dos> exactly
	[23:18] <Dr_Emann> But it's before 3.0.0
	[23:19] <TheHippo> but is not stable....
	[23:19] <back2dos> well, actually you pass on to version 3.0.0 and then you enter alpha stadium .. and you might be there for a while
	[23:19] <Dr_Emann> So for instance, were haxe to use your verions, we might release at 3.0.8?
	[23:20] <back2dos> that's the idea
	[23:20] <jayoneil> so with your system you might have 3.0.0-alpha, 3.0.1-alpha, 3.0.2-beta, 3.0.3-rc
	[23:20] <jayoneil> and then 3.0.4 is the first production ready version?
	[23:20] <back2dos> yep
	[23:20] <TheHippo> now this is confusing.... 3.0.0-alpha < 3.0.1-beta < 3.0.0 ?
	[23:20] <back2dos> you might even go up to 3.1.5-rc before releasing, since you realize you want to add some crucial functionality
	[23:20] <TheHippo> now = no
	[23:21] <back2dos> nope
	[23:21] <jonasmalacofilho> yes, but then won't 3.0.1-alpha take precedence over 2.7.8?
	[23:21] == jdonaldson [~Adium@24.22.82.242] has quit [Quit: Leaving.]
	[23:21] <back2dos> 3.0.0-alpha < 3.0.1-beta < 3.0.2
	[23:21] <back2dos> you cannot decrement the patch counter
	[23:22] == jonasmalacofilho [bd786ac1@gateway/web/freenode/ip.189.120.106.193] has left #haxelib []
	[23:22] <back2dos> when you reset it after an update, you may "enter a pre-release phase" and pass from alpha to beta to rc to release in that order (or leave out any stage)
	[23:22] <Dr_Emann> It makes it easier, for sure. having it just as a tag. But I kinda like the idea of releasing at exactly 3.0.0. alphas and betas should be used behind the scenes.
	[23:22] <jayoneil> hmmm I get it, but I think I'm so conditioned to think of "3.0.0" as the "stable" release
	[23:23] <TheHippo> yes @ jayoneil....
	[23:23] == qwebirc88971 [bd786ac1@gateway/web/freenode/ip.189.120.106.193] has joined #haxelib
	[23:23] <back2dos> hmm, well ... honestly I'm not used to "stable" software, but ok :D
	[23:23] <TheHippo> you do not you next big release to be 3.1.45....
	[23:24] <jayoneil> @back2dos haha, so true
	[23:24] <TheHippo> you do not want your next big release to be 3.1.45....
	[23:24] <delahee> Makes sense although i doubt everybdy will be happy :)
	[23:24] <Dr_Emann> I think it kinda violates existing conventions. Everyone releases version 3.0 beta, then 3.0.
	[23:25] <delahee> ...leading to never release :)
	[23:25] <back2dos> hmm, yes, maybe ... I find that counter productive ... for example the haxe release has been delayed month after month because we want the 3.0.0 to be stable and feature rich ... technically every complex project needs to go through a long phase before becoming stable
	[23:25] <delahee> +1
	[23:26] <back2dos> but ok, let's just add it for now
	[23:26] <qwebirc88971> yes, but if pre-release tags also increment (at least) the patch version, than why use them at all?
	[23:27] <TheHippo> okay... but keep in mind that haxelib ist mostly for developer who want something stable to work against... if's you want bleeding egde you probably have a checkout somewhere on your hard disk...
	[23:27] <qwebirc88971> I think the point of them is to tag something as !release
	[23:27] <back2dos> because firstly alpha, beta and rc have a well defined meaning and secondly you might want to simply get the latest stable
	[23:28] <delahee> It improve perceptual consistency which is goooood
	[23:28] <back2dos> what does?
	[23:28] <Dr_Emann> In theory, I like it. But in practice, conventions already exist that alpha, beta, and rc apply to a version that doesn't exist yet.
	[23:29] <back2dos> not exactly true ... there's projects that are in permanent beta ... some are honest about it, some not ;)
	[23:30] <delahee> Haxe 2.11 should remind us all that ...
	[23:31] <jayoneil> I think I'd put my vote in on the existing convention, even if it is a little less logical/honest
	[23:31] <back2dos> there's a lot of conventions ... there's also odd/even for unstable/stable and what not ... I would simply denote an unstable branch as -alpha until it is stable, but anyway
	[23:31] <back2dos> I see that you are all quite alienated by this, so it's probably best we just go with tag + tagNum
	[23:32] <TheHippo> on a related but slightly different topic... should the haxelib accept updates for older versions to allow keeping and older version "up to date".. some kind legacy support?
	[23:32] <jayoneil> haha or we could go get some counselling to help us work through our illogical issues
	[23:33] <jayoneil> @TheHippo if we have some kind of semver-like support, then uploading an "old" library would be just fine, the server would still know how to search for the most relevant version
	[23:33] <jayoneil> I think it should be allowed
	[23:33] <back2dos> uhm, you mean that you push 2.3.4 and then 1.8.7?
	[23:33] <TheHippo> yes @ back2dos
	[23:33] <back2dos> that should be allowed
	[23:33] <Dr_Emann> Yea. +1 for that
	[23:33] <TheHippo> cool.. :-)
	[23:33] <back2dos> as long as both individually are valid on their branch
	[23:33] <jayoneil> It wouldn't work at all with the current system which is purely string based ;)
	[23:34] <back2dos> technically 2.x.x and 1.x.x are two different projects
	[23:34] <delahee> Maiy i suggest that overwriting a version should be forbidden ? Discouraged ?
	[23:34] <Dr_Emann> discouraged.
	[23:34] <back2dos> agree
	[23:34] <back2dos> I don't really see why that's necessary
	[23:35] <TheHippo> semver specs disallow this...
	[23:35] <jayoneil> that's where the semver "build" option comes in handy :)  But for simplicity, you could just discourage it
	[23:35] <back2dos> just bump the patch counter
	[23:35] <Dr_Emann> "Oops. Accidently pushed just the test directory, not the full repository"
	[23:35] <delahee> There are a lot of libs now broken in haxelib because of this.
	[23:36] <back2dos> yes, just overwrite it
	[23:36] <back2dos> it's ok
	[23:36] <back2dos> everybody makes mistakes
	[23:36] <jayoneil> @back2dos, I think bumping patch is just fine
	[23:36] <TheHippo> there should be an option to overwrite and old version... e.g.: you accidentially commited some of your passwords within the haxelib file..
	[23:36] <jayoneil> so is it  MAJOR.MINOR.PATCH
	[23:36] <jayoneil> MAJOR.MINOR.PATCH-TAG
	[23:36] == skial [~skial@92.21.172.0] has quit [Quit: Bye]
	[23:37] <jayoneil> or MAJOR.MINOR.PATCH-TAG.TAGNUM
	[23:37] <back2dos> we can filter out dense patch updates on the site to keep noise down
	[23:37] <jayoneil> or are we leaving the tag number out?
	[23:37] <jayoneil> on the site you could just have  a "stable only" or "all releases" toggle
	[23:37] <back2dos> I think we best put the tagnum in for now and I will be nagging you until you agree ;)
	[23:38] <delahee> Lol
	[23:38] <Dr_Emann> Lol. I vote tagnum.
	[23:38] <TheHippo> +1 tagnum....
	[23:38] <TheHippo> but keep nagging... :-P
	[23:38] <delahee> Pass dont care
	[23:38] <back2dos> technically the site should be able to display multiple versions
	[23:39] <back2dos> I think that'd be cool
	[23:39] <jayoneil> yeah I'm for the site displaying the latest stable by default, but having a list of all other versions, which you can click into
	[23:39] <jayoneil> (and, get haxedoc documentation for)
	[23:40] <back2dos> the thing is, you might actually be having foolib 2 and foolib 3 which are both stable and under active development
	[23:40] <back2dos> the site layout should be able to accommodate that
	[23:41] <delahee> An auto defer to an actual changes.txt or patchlog would be nice too :)
	[23:41] <back2dos> also, I have two other questions:
	[23:42] <TheHippo> and support for a displayable Readme.md....
	[23:42] <back2dos> 1. is anybody opposed to ditching xml?
	[23:42] <Dr_Emann> Maybe that could be in the config json? either the changes, or a file name for a changes text file
	[23:43] <delahee> Can you elaborate the need to switch for the record ?
	[23:43] <back2dos> people said JSON is better ... so be it ... I simply think there should be a single format
	[23:44] <back2dos> personally I also prefer JSON but I don't think this really matters
	[23:44] <delahee> Imho i perceive it as trending but i dint really care :)
	[23:45] <delahee> Fine
	[23:45] <jayoneil> @back2dos, I'm not opposed.  Definitely trending
	[23:46] <delahee> We shld reject it just for trending in fact.. :D
	[23:46] <back2dos> well matt has a pull request to support both in fact ... but I think we should be having only one
	[23:46] <jayoneil> though I won't put myself in the "holy war against Xml" camp, haha
	[23:46] <AndyLi> what about JSON being valid haxe expr?
	[23:47] <TheHippo> i will not vote against ditching xml... ;-)
	[23:47] <AndyLi> I meant easier to read for a haxer
	[23:47] <back2dos> Ok, to rephrase that: Nicolas sanctioned switching to JSON. Does anybody see a need for backward compatibility?
	[23:48] <jayoneil> I'm in favour of having only 1.  Tools like "mlib" work with the Xml at the moment, but it would be easy to refactor them to work with JSON.  Easier in fact
	[23:48] <jayoneil> @back2dos, I'd just have a tool which converts the old Xml to the new JSON
	[23:48] == delahee [~androirc@ip-3.net-89-2-182.rev.numericable.fr] has quit [Read error: Connection reset by peer]
	[23:49] <back2dos> agreed
	[23:49] <back2dos> and now the second question:
	[23:49] <back2dos> I was wondering whether it might be a better idea to not carry so much stuff around in the cfg json?
	[23:50] <back2dos> like the contributors and what not
	[23:50] == ousado [~ousado@unaffiliated/ousado] has joined #haxelib
	[23:50] <back2dos> these are basically things that apply to the project and not the version
	[23:50] <jayoneil> just put that on the site, rather than the json?
	[23:50] <jayoneil> yeah that is fair
	[23:51] <jayoneil> haxelib projectmanage myproject addcontributor jason?
	[23:51] <jayoneil> haha for verbosity
	[23:51] <Dr_Emann> Will that go into the same or different database?
	[23:51] <back2dos> sure, some nerd might enjoy browsing the locally installed JSON files to look for links to the site
	[23:51] <back2dos> but I think it's ok to not cover for that
	[23:51] <back2dos> same database
	[23:51] <TheHippo> hm... i don't know how many project's acutally have multiple contributors... and you only need to add them once....
	[23:52] <back2dos> actually currently the server extracts the data from the zipped xml and then puts it in the db
	[23:53] <back2dos> well, currently I need to update a haxelib if I want to add a contributor ... what does the changelog say? "added jason to the JSON"? :D
	[23:53] == delahee [~androirc@ip-3.net-89-2-182.rev.numericable.fr] has joined #haxelib
	[23:53] <jayoneil> is there much left to ask?
	[23:53] <jayoneil> I'm going to have to go soon
	[23:53] <back2dos> I think it would be ok to do that through the web interface
	[23:54] <back2dos> possibly through the command line
	[23:54] <jayoneil> I'm okay with removing project management stuff from the haxelib.json file
	[23:54] <back2dos> anyway, not important now
	[23:54] <back2dos> I think everything important has been said
	[23:54] <back2dos> I'll talk to ohloh tomorrow
	[23:54] <TheHippo> if kick these kind of options out of the json file i would be mandatory to this at least via the haxelib tool AND the website..
	[23:55] <TheHippo> since both communicate against a remoting endpoint it should be that hard..
	[23:55] <back2dos> you'll check whether/how we can use apache to route legacy stuff
	[23:56] <jayoneil> @back2dos yep
	[23:56] <back2dos> I'll get the db semver ready