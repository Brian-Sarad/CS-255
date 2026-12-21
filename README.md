# CS-255
What was the DriverPass project?

My client was DriverPass. Liam wanted a website that would help students prepare for the DMV driving test. Students could choose a training package and schedule driving lessons. Students with Package Three would also have access to online classes and practice tests. The website would let the secretary book lessons for students who call or come into the office, and it would let Liam see who booked, changed, or canceled an appointment.

What did I do well?

I think I did a good job explaining what should happen when a student needs to change a lesson. Say a student has a lesson on Tuesday and wants to move it to Thursday. The system needs to make sure a driver and car are free on Thursday before it opens up Tuesday for someone else. If the change falls through, the student still has their Tuesday lesson. If it goes through, Liam can see what changed, who did it, and when.

What would I revise?

I’d go back to my activity diagram for booking a new lesson. I’d put the availability check and the save attempt in separate steps. A time can look open when the student first picks it and then get booked while they’re finishing the form. I’d show what happens in both cases and make it clear where the student can try a different time or stop.

How did I use the client’s requirements?

I looked at how each person would actually use the system. For example, a student could book from their phone, or the secretary could make the same booking while talking to them on the phone. I designed both paths to check whether the student has enough hours left in their package and whether a driver and car are available for the full two hours. Looking at both situations helped me account for how students book lessons and how the office already helps them.

How would I approach a future design?

I’d start by asking the people who’ll use the system to walk me through something they do regularly. Then I’d write down what the system needs to do, use a use case diagram to show who does what, and use activity and sequence diagrams to work through the steps. I’d go over the diagrams with users and use their feedback to decide what to test. For DriverPass, I’d have a student and the secretary try to book the same driver and car at the same time and check that only one reservation goes through.
