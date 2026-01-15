# What did you learn about using Fragments and Navigation Components?

Using fragments and the Navigation Component taught me how to break an application into modular and reusable UI sections. I learned how navigation actions simplify fragment transactions and automatically handle the back stack, reducing manual code and potential errors. The navigation graph also helped in visualizing screen flow and maintaining a consistent navigation structure throughout the app.

# How did you make your UI adaptive to different screen sizes and orientations?

The UI was designed to adapt automatically based on the device’s screen size. Separate layout resources were created for larger screens such as tablets, allowing adjustments in spacing, text size, and overall layout structure. By leveraging Android’s resource qualifiers, the app seamlessly switches between phone and tablet layouts without requiring additional logic in the code.

# What challenges did you face when combining Bottom Navigation and Tabs?

Combining Bottom Navigation with tab-based navigation introduced challenges related to fragment hierarchy and lifecycle management. Handling a fragment that contains multiple child fragments required careful coordination to avoid unnecessary reloads and state issues. Ensuring smooth interaction between Bottom Navigation, ViewPager2, and tab fragments was essential to maintain a consistent and stable user experience.
