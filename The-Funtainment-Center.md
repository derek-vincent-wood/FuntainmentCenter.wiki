Welcome to the FuntainmentCenter wiki!

The following project is meant to document the design and construction of a table that I am designing. I thought it would be neat to track the design process in Github since I will be using SketchUp for the initial design.

# The Problem: Why build a table?

I recently finished building my first ever desktop. It is a powerful machine, with a 3.2GHz processor and an RTX 4070 graphics card. I would like to use an ethernet connection directly to my router, rather than using a physical cable. However, my router can only be located in the back corner of my condominium's living area, next to the TV. Because I want to be able to use the computer for entertainment as well as working on technical projects, I would like to keep the TV and desktop next to each other, ideally with the monitor and TV on the same surface. This would allow me to display content on both the desktop's monitor and the TV, which would be ideal for entertainment. This would be a considerable improvement on the existing setup, which is simply putting my monitor on a coffee table that I hastily put in that corner of the living room.

![LivingRoom_PostPCBuild](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/7152d193-5c48-4728-8538-317ae3b20096)


To achieve this, I would need about 72 to 96 inches (6 to 8 feet) of space along that wall. The TV is 38 inches wide, my monitor is 24 inches wide, and I have miscellaneous peripherals and knickknacks (router, keyboard, speakers, Arduino, game console, etc) that I would like to have on it. The desk I use in my office is 60 inches wide, and given that I only tend to use 80% of it, 48 inches is mathematically and personally the ideal workspace. I decided to simply double this to provide space for the TV. I made sure that I would have enough clearance to open the basement door when I came to this decision. The wall is 136 inches wide and the basement door needs 32 inches of clearance to open and close properly, leaving me with 104 inches of space to use. This gives 8 inches of tolerance, which should account for any errors in measurement and still make large moving objects into and out of the basement safe.

Depth of the surface proved to be another challenge. The distance from the wall to the molding along my back door is 41.75 inches, with the molding strip in the corner reducing that space by about 2 inches. See the image below This left me with a depth of 39 inches at best since some molding on the floor eliminates some space as well. Not being able to find a table that matched the width requirement above while also not exceeding this depth limit ultimately drove me to consider simply purchasing a piece of table top material and placing it on a supporting structure.

![LivingRoom_BackdoorAndCorner](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/d113072f-381d-4e54-8ae7-7148a02c5639)


In terms of height, I decided to use the height of the desk I use in my office, which is 29inches, which is comfortable for me. The choice was somewhat arbitrary beyond this.

## Design: Measure first, material after

With the above space considerations in mind, I went about planning the design of the table. I knew that I wanted to use a countertop material with a thickness of 1 inch to support the load I would be placing it, so I decided to plan the structure first, and then I could choose a material based on the design and cost. At this point, I tried sketching out some ideas on paper, but I have never been particularly good at drawing. SketchUp is a wonderful Computer Aided Design (CAD) software, and its web version is free, so I began teaching myself how to use it.

For the sake of simplicity, cost, and maximum confidence about supporting the weight of the tabletop, I decided to use 4x4s for the table legs. While in hindsight this may have been excessive, they are solid and provide extra space if I want to mount a surge protector or wire clips on them. 4x4s are 3.5 inches long by 3.5 inches wide, so I made a model of them that was 28 inches tall.

![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/df22a7df-2d45-450e-b704-ce729b160028)

I then began designing my table top. I assumed that I would be making it 36 inches deep at first and designed it with that assumption in mind, but a coworker informed me that he had some 26 inch deep sections of pine board that he was looking to give away (see "The Top" section), so I resigned my table top based on that.

![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/2fe6979e-8999-453d-ac77-104e20578e18)

I then placed the tabletop on top of six of the 28 inch 4x4s. Four of the legs were at the corners, and six were the front and back midpoints of the tabletop. I also added some dimension markers to provide helpful guides as I began adding additional components

![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/24c665f0-7c94-4167-b96a-64e82ed0881b)

Given the layout of my living room, I knew that I would want to be able to fit my desktop under the table, and that I would also want a shelf below the TV side of the tabletop. My desktop is 18.5 inches tall, 8.5 inches wide, and 17 inches long. I decided to make a component representing this. To ensure that I would have the appropriate amount of airflow around the computer and be able to comfortably access the power button and USB ports on top of it, I treated its dimensions as 20 inches tall, 10 inches wide, and 20 inches long. While possibly a little excessive in terms of tolerance, I wanted a guarantee that I could fit it under the table safely and still be able to access it.

![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/8f2c1199-16ab-40d0-8e17-7f68d343b99a)

For the shelf, I decided that I would plan on using a 0.5 inch thick piece of wood for it (likely plywood or some other type of project board). Thus with a desktop height of 20 inches, a tabletop of 1 inch, and a shelf of 0.5 inches, I have 7.5 inches of shelf space. To give the desktop additional space, I decided to let the gap between the top of the shelf and bottom of the tabletop be 7 inches. To provide horizontal supports for the shelf, I created a 19 inch 4x4 component and placed two of them between the rightmost vertical legs of the table. More dimension markers were also added as guides.

![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/a6985d2a-65dc-4fab-b18d-d726d9036722)

The shelf offered the greatest challenge of any particular component. Unlike the other pieces which are all just rectangular prisms, the shelf is a rectangle with four squares removed from it at each of the corners. The inside the shelf needed to be 19 inches wide by 42.75 inches long, with the cutouts for the table legs being 3.5 inches each. At its longest, the shelf would be 26 inches wide by 49.75 inches long. I made these shapes using the rectangle tool, added dimensions, deleted the squares for the legs, and pulled the shape up by 0.5 inches

![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/e3f81c81-4435-476c-aa38-14473ed456f8)


![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/4e80e6b0-07d2-4701-94ff-3e76f0e8191e)

I then put the shelf on the horizontal supports and added dimension markers to confirm my design

![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/3bfd2df4-2854-4c63-b5d1-1f794db4b840)

Lastly, I provide shear support along the back of the table, and to provide an additional place to anchor the shelf to, I added two 42.75" inch horizontal 4x4s along the back of the table. I likely could have used 2x4s, but I like the flush appearance of the 4x4s, the prospect of space for wire clips, and the lack of concerns about centering narrower components.

![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/e2daca2e-6061-486e-9342-eeee473c58cc)

And that finished the design plans! I moved the PC model under the right side of the table, and finished my design. My intention is to hold the table together with either screws using pocket holes, or bolts using brackets, but as of writing, I am currently undecided

![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/5ee458aa-6300-45d8-bd7e-05bae9eedd93)


## Addendum: Measure twice, cut once

Immediately after I saved my work, I realized that with the shelf being as low as it was, that I was actually tighter on space above my computer than I realized. While working on the above sections, I had a phone cable plugged into a USB port on top of the desktop. At it's peak, the cable was two inches above the desktop. I decided to raise the shelf by an additional inch.

During this redesign phase, I also implemented a second shelf. As of the time of writing, I am currently debating if this is worth it. It looks nice, but will incur additional costs
![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/dd4783a4-0911-46df-96a0-7d28a60983e5)

## A Joining of Pocket Holes and Pain: Another Addendum
After coming up with the above, I found myself engaged in another conversation about how to best join the pieces of 4x4s. After hours of conversations regarding the use of dowels, pocket holes, brackets, and lag bolts, I realized that trying to use 4x4s for the horizontal pieces was too difficult. I instead revised the design to use 2x4s for horizontal support. This required a redesign of my shelf, but it should hopefully reduce the complexity of the project by allowing me to use pocket holes for joining the horizontal and vertical pieces together
![image](https://github.com/derek-vincent-wood/FuntainmentCenter/assets/84251104/fbe221a4-794b-43fa-b034-ed9ae8a25b96)


