**Q: Where can I download StableApproach?**\
A: https://github.com/Clamb94/StableApproach/releases

***

**Q: Can StableApproach grade/rate my approach and landing?**\
A: Giving a grade to an approach and landing is not the goal of StableApproach. There are many factors which make a landing a _good_ landing.\
Those factors vary greatly by aircraft type, runway conditions, weather and much more. Therefore, StableApproach will just show you if something was _unsafe_.

***

**Q: My approach was shown as UNSTABLE, why?**\
A: Move your mouse cursor over the failed requirement (like _approach speed_). A popup will show you what to look for the next time.

***

**Q: I got a _high sinkrate_ warning, but the approach required a high sinkrate**\
A: At the moment, StableApproach considers a 3° approach path as normal. Only when flying an ILS approach, StableApproach can detect a steeper approach. This does not work with RNP or non-precision approaches (yet). In those cases the warning can be ignored.

***

**Q: I'm always getting a HARD LANDING (G) on smaller (general aviation) aircraft**\
A: This means, the G-force during touchdown was high. However, small aircraft like C152, C172, PA32 etc. don't have a very good suspension, compared to airliners. The default-values are designed for larger aircraft. You can manually remove those requirements by going to:\
Plugins->StableApproach->Settings->Aircraft. In the requirements list, select the "Touchdown g-force" Group and DELETE it on the right side.

***

Any other questions?\
Join our [Discord](http://discord.stableapproach.net/)
