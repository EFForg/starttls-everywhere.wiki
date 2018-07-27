The list must stay as up-to-date as possible.

Unlike web clients (browsers), mailservers do not have a “regular update” channel that we can hook into. So we need to introduce this channel ourselves.

The ideal installation process for any email sysadmin would be:
 - single-line install command (e.g. apt install starttls-policy)
 - post-install hook asks user, do you use one of [supported MTAs]? Otherwise, write your own script to convert the policy file into configuration rules, and hook it in [like this].

There are four “layers” of functionality we need to provide for the list updater tool:
 1.  A way to package, distribute, and install (2) on various OS.
 2. A mechanism to run (3) at a particular frequency (cronjob, Linux daemon)
 3. A script to fetch and verify the JSON file, and run (4).
 4. First-party plugin or custom post-fetch hook (provided by user in a config file, maybe) which transforms the verified JSON file into a config file for the MTA of the user’s choice.

So, some questions we will have to answer:

### Should the script (3) also update itself, or should we rely on (1), the packaging and distribution mechanism, to do this?
TLDR: Writing a self-updating script is expensive, but may be worth it for upgrades.
There are two main types of updates we might want to allow:
 1. Extremely critical security or functionality updates
 2. Feature updates
(1) is important to enable in case of emergencies-- for instance, if the signing key ever changes. (2) is less important, since the STARTTLS policy list updater should be as minimalistic as possible. It still would be nice to have (2), especially in the case that we want to change the list to allow for additional types of policies.

Writing a self-updating script is very complex, as we’ve seen with Certbot. However, it allows both types of updates to spread quickly and efficiently, at the cost of a lot of maintenance effort.

Relying on OS packaging to distribute updates is also not ideal, since there is some amount of latency and politicking in case we might need to ship urgent security updates. And even if package maintainers do help fast-track urgent, high-priority updates (do they?), and if we only care about shipping timely critical security updates, how will users discover that their update tool is somehow severely out-of-date and broken? Do we need to wait for them to manually re-install the update tool?

### Cronjob or Linux daemon for (2)?
TLDR: Probably a cronjob. Daemons are more performant but slightly more complex (what do you do if it exits?). Since the frequency of the event we need to run is pretty low, we don’t gain much from the performance aspect.

For (1), should we rely on OS package maintainers to take care of starting/stopping the daemon/cronjob? Or do we want to build OS-level packages ourselves, where each package takes care of this problem on its own?
TLDR: I don’t know right now. This is the question I’m most unsure about, and may also depend on whether we decide to release a self-updating script of some sort (since it may be more difficult to distribute a self-updating script via traditional OS packaging). Building OS-level packages ourselves allows more flexibility in what we can actually do with the script, but comes at a slightly larger overhead where you’d have to look up the installation command rather than “apt install”.

### How easy should it be for people to build their own native integrations?
TLDR: That’d be great, but it’s too much work. In order to make it easy for mailservers to integrate this update tool natively, we may need to write library bindings in C, or some other low-level language. There’s a large potential overhead here; there’s not much experience at EFF with distributing low-level C libraries, especially w.r.t. the build/packaging question. In addition, it remains to be seen whether people will actually want to build native integrations-- the impetus for this may only come after the list sees significant amounts of adoption.

As such, we’ll probably punt this question for now, and address it if it comes up in practice.

### What language should we write (3)/(4) in?
TLDR: Probably Python. (4) already exists as a Python package. Since there’s a lot of engineering work being done in Certbot to solve similar packaging problems, it may make sense to bootstrap off of that work and also write (3) as a Python package. Since the updater will be relativley minimalistic, we may not suffer some of the problems Certbot has had, like dependency bloat, but we may have different problems, such as the necessity for daemon-like behavior.
