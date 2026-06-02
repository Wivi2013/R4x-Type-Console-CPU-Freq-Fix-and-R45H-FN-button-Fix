## R4x Type Console CPU Frequency Fix
As anyone with tinkering in their minds, I couldn't keep myself quiet when I noticed that my R36H Pro Max (R45H) had the CPU setted to work up to 1296 MHz, instead of 1512 MHz.
That said, I went digging to why and how I could make it reach the max rated frequency that both my R36S and R36H where reaching.

# What was going on?
I went and looked at some settings on the OS, foolishly thinking that it would be the actual issue. Turns out Linux is harder to mess up even if you try.
After failing on the software side I decided to go through the rabbit hole of firmware, meaning I had to look at what is going on inside .dtbs and understand what they do.
DTBs are very important to those consoles, since it contains their base firmware and tells what the hardware should be configured to run.
I started looking at CPU tables, and found the opp tables. I compared to the dtb I had been using on my R36S and notice that the whole 1512 MHz table was missing.
I copied the table from the R36S DTB and pasted into the R45H DTB. Compiled it and voalá. It worked PERFECTLY, showing from 1080 MHz to 1512 MHz available.

# What have I done
I looked into all available and compatible OSes to 4 inch RK 3326 devices that are considered as "genuine" (according to the R36S Community) and checked all stock dtbs if they had such limitation.
Turns out this "issue" has not been noticed by most devs, which I don't blame them since dtbs are one hell of a mess. I modified all dtbs accordingly and tested them to see if they trully worked as they should.

# The following OSes have been checked and their dtbs have been fixed.
- **ArkOS 2.0 AeUX** - FN button on R45H now working.
- **ArkOS4Clones**
- **dArkOS** - FN button on R45H now working.
- **Pan4Elec** - FN button on R45H now working.
- **Andr36oid**

# Instructions on how to install
Since every some OSes have different ways to do things, I included a handy .txt file inside every package for their respective OS.
It is mostly drag and drop files so it is pretty easy.

# Disclaimer
I would guess that whoever made the .dtb originally for the R46H had the battery temperature in mind, but clocking the CPU to 1512 MHz did not generated more heat than running it at 1296 MHz.
The voltage tables on both frequencies are the same so we are merely using that power more efficiently. I have not tested, numbers wise, if it did yield a performance uplift, but heavy PC ports feel smoother.
But with any modifications like that, use it at your own risk. I am not responsible if your console kaput but I really dbout this will do any tangiable damage to anything. Remember: The R36H and R36S already run at those frequencies.
