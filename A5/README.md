# A5: Reflect

**Course:** 41934 Advanced Building Information Modeling (BIM)  
**Focus area:** Indoor & Energy -> Building acoustics. <br>
**Tool:** BR18 R'w Requirements checker <br>
**Case model:** `26-01-D-ARCH.ifc`, however the tool works on any IFC. <br>
**Group:** 13 <br>
**Group members:** Kean (s263857), Oliver (s215300) & Sigurd (s223468) <br>


## Introduction

Our project focuses on using OpenBIM to identify the required airborne sound insulation (R'w) between rooms in educational buildings according to BR18 §§368–376. We developed a Python-based tool that reads IFC models, allows users to classify rooms by function, identifies adjacent room pairs, and determines the required R'w values for the separating walls, based on BR18 Table 3.1. The results are presented in tables and visualized on floor plans, while cases requiring additional information are flagged for manual assessment.

The intended use case is to support acousticians and building designers during the planning and design stages by making it easier to identify acoustic requirements. The tool determines the required sound insulation but does not verify whether the existing walls comply with these requirements.

### Previous assignments

- [A1 – Forensic BIM](https://github.com/OliverBonde/IND_26_13/tree/main/A1)
- [A2 – Use Case](https://github.com/OliverBonde/IND_26_13/tree/main/A2)
- [A3 – Teach](https://github.com/OliverBonde/IND_26_13/tree/main/A3)
- [A4A – Our tool](https://github.com/OliverBonde/IND_26_13/tree/main/A4A)
- [*A4 – Starter-framework version of our tool*](https://github.com/OliverBonde/IND_26_13/tree/main/A4)

# Group reflection: Feedback on the tutorial

### Summary of peer feedback

We received very limited feedback on the tutorial apart from comments such as "great work", and therefore there is not much direct feedback to reflect on. However, the positive response indicated that the tutorial was easy to follow and that the functionality of the tool was communicated clearly.

### Did the tool address the identified use case?

The tool we developed ultimately addressed the core processes identified in our original use case from A2. The purpose of the tool was to assist acoustic engineers in classifying rooms, assigning room usages, and identifying the corresponding airborne sound insulation requirements according to BR18 requirements.

During development, we shifted our focus more toward the user interface and the interaction between the user and the tool. As a result, our original BPMN diagram remains relevant, but the updated version became less focused on the technical functionality of the tool itself and more focused on the interactions and decision-making processes of the user. While the implementation does not automate the entire workflow, it successfully supports the user in navigating the IFC model and identifying the relevant sound insulation requirements in a structured way.

### Advanced Building Design stage

The tool is primarily intended for use during **Stages B and C**, where the room layout is largely defined but wall configurations can still be modified. At these stages, the tool can support decision-making and help ensure that acoustic requirements are identified and considered before the design is finalized.

The tool has the greatest value when room functions have been assigned and the architectural layout is sufficiently mature to evaluate relationships between spaces. Since the tool identifies sound insulation requirements based on room usage and adjacency, it can support both architects and acoustic engineers during the detailed design process.

In **Stage D**, the tool can also be used as a validation tool to check the final model and verify compliance with the specified requirements. However, opportunities for design changes are more limited at this stage, making the tool more useful as a quality assurance tool rather than a design support tool.

---

# Individual reflection – Kean

### Learning experience for the chosen concept

#### Initial and final competency level

- **Beginning of the course:** When this course started, I was super confused about how to navigate this digital platform of tools, such as Blender, which was new to me. I thought I had to learn these tools quickly and build up a certain program expertise. In a way that was still necessary, only this time it would mostly be about Visual Studio and GitHub. I am not a coder, and I didn't have any courses related to coding or anything similar during my bachelor. In A2 we rated how confident we were in Python, and I put 0, so on the Analyst levels I started below level 1. It was a little daunting to start, and I thought it would be super complex to work in this.

- **End of the course:** Through time I realized that the most important tool was, ironically, the AI. This might sound like AI propaganda, but this tool is so flexible and versatile in its uses that the sky is the limit. I still cannot code. I admit I used the AI for "coding" tiny parts of the assignments, and mostly for troubleshooting our processes on the path through the assignments and lectures. I would now say I am around Analyst level 2: I can look through a model in Bonsai and run and adapt a short IfcOpenShell script, but not write a tool like our A4 myself.

One of the best things I enjoyed in this course was the ability to just spend hours brainstorming and discussing ideas, learning about thought processes and the angles of different concepts, rather than focusing on tool expertise. Through this course I have learned to see the flow of information, and the value of having a source of information that is able to present itself in multiple dimensions and magnitudes of data modelling. A medium as flexible as IFC is an incredible node of information, and one of the main points of the course is to connect it into proper hubs that are able to translate it and receive feedback from both the provider and the receiver of the data.

Our own project showed me how much that flow depends on people. In A1 the report said the new exterior walls had a U-value of 0.12 W/m²K, and the model said 0.88. In our acoustic tool, the BR18 rules turned out to be mostly a table. The hard part was knowing what each room is used for, because in building 2601 the room function is typed by hand ("boots", "Boots"). In A2 we wanted the tool to work that out by itself, but in A4 the user ended up choosing each room's category. I was a bit disappointed at first, but I think it was the right call, because the acoustician is the one who knows what a room is used for.

#### Remaining learning needs

I need to learn more Python, so I can read code without asking AI every time, and how IFC connects spaces, walls and openings. I would also like to learn IDS, which I tried during A4 but Tim said was not needed. Most of our tool's limitations come from information missing in the model, and IDS is a way to ask for that information up front.

#### Future applications of OpenBIM

I mostly see myself using OpenBIM together with LCA, which is my specialisation. LCA needs material data from the model, and that will probably have the same problems as our room names: missing, or typed by hand.

### Process of developing the tutorial

#### Relevance to future thesis work

I wrote the first draft of our A3 tutorial, "From an Interest to a Buildable BIM Tool Idea". The useful part was not the code but the steps: what is in the model, what is missing or typed by hand, and would the idea work on another building. So yes, especially the question from step 3: which information does the idea depend on, and is it really there? I would ask that for any thesis that uses a building model.

#### Freedom of choice in use cases

No, I would not have preferred less choice. As the only group in our focus area we had to define the problem ourselves, and that is where I learned the most. What I missed was a clearer overview of what each assignment requires and what is extra.

#### Number and selection of tools

For me it was a lot. GitHub alone took me a while; at one point I committed a whole virtual environment folder to our repo. The important ones were Bonsai, IfcOpenShell and GitHub, and of course the AI. I would introduce the node-comply template earlier, since it came two weeks before the A4 deadline and I found it confusing to set up.

### Future use of advanced OpenBIM

#### OpenBIM in the thesis

Probably yes, but more for getting information out of models than for building big programs. I take Advanced Building Design next spring, and our tool is meant for its stages B and C.

#### OpenBIM in professional life

Yes. A lot of calculation work is being automated, like our BR18 lookup, and what is left is deciding what to check and whether to trust the result. Tim said our tool was pretty cool but too much, and wanted just the core calculating function, simple enough for others to use. That taught me that even with AI, if I can't explain the code, I can't really stand behind the result.

### Wrap-up: Journey through A1–A5

I have learned meaningfully that there is no true "objective mistake" or "problem". The users of these data points are human, and the only being that can put a value on your work is another human being. Therefore it is important that we don't view our problems so narrowly through the lens of direct failure, but maybe through the lens of expectation and the emotional mark attached to the present dilemma.

Our professor Tim, though slightly misunderstood in his pedagogical approach, has amazing perspectives and angles on ideas and problems. For a long time I found the course vague, and I often wanted to know exactly what to hand in. But his wide capacity for an asymmetrical process of logical thinking is challenging, and a delight to reconstruct and participate in. I wish to relive these conversations about how information, a problem or even human behaviour is seen from a certain discipline and gravity. One of the most important things Tim teaches you is to evaluate whether a piece of thought should be allowed to contend for a place in your idea, and to think the idea through to the end.

Looking back from A1 to A5, we checked one value against a report, chose our own claim, explained how we got to our idea, built the tool and are now looking back at it. I came in not able to code, and I am leaving still not really able to code. But I understand much better how information flows through a model, and that the people using it are the ones who give it value.


---

# Individual reflection – Oliver

### Learning experience for the chosen concept

#### Initial and final competency level

- **Beginning of the course:** [Level and explanation]
- **End of the course:** [Level and explanation]

#### Remaining learning needs

[What do you still need to learn?]

#### Future applications of OpenBIM

[How might you apply OpenBIM in the future?]

### Process of developing the tutorial

#### Relevance to future thesis work

[Did the course help you formulate or answer questions relevant to a future thesis?]

#### Freedom of choice in use cases

[Would fewer choices have been preferable? Why or why not?]

#### Number and selection of tools

[Was the number of tools appropriate? Should any be added or removed? Which ones and why?]

### Future use of advanced OpenBIM

#### OpenBIM in the thesis

[Are you likely to use OpenBIM tools in your thesis? Why or why not?]

#### OpenBIM in professional life

[How likely are you to use these tools professionally over the next ten years?]

### Wrap-up: Journey through A1–A5

[Reflect on your overall development, key lessons and how the assignments relate to each other.]

---
# Individual reflection – Sigurd

### Learning experience for the chosen concept

#### Initial and final competency level

- **Beginning of the course:** My BIM experience was primarily concentrated in Revit and other Autodesk software. I had very limited knowledge of IFC and was not aware of the potential that OpenBIM offers.

- **End of the course:** Through this course, I gained experience working with IFC data through Python and developed a much broader understanding of how BIM models can be utilized beyond traditional modelling software. I now see many potential applications, including the evaluation of structural members, building stability analyses, quantity take-offs for MEP systems, and other automated engineering workflows.

#### Remaining learning needs

I have gained a solid introduction to OpenBIM and IFC-based workflows, but I still need to develop a deeper understanding of the IFC schema and how different disciplines structure and exchange information. I would also like to improve my Python programming skills and learn more advanced methods for processing and analysing building data.

#### Future applications of OpenBIM

I expect to use OpenBIM extensively in the future, particularly for automating engineering tasks and extracting information from BIM models. OpenBIM has the potential to support decision-making throughout the design process and improve collaboration between disciplines by providing accessible and standardized building data.

### Process of developing the tutorial

#### Relevance to future thesis work

I believe this course has the potential to inspire a thesis topic related to how different disciplines can collaborate more efficiently through OpenBIM. Even at the early stages of design, there should be clear guidelines for how building elements are defined and how information is structured. This would allow multiple stakeholders to benefit from the same data later in the design process. Establishing such a framework is a complex challenge, but creating more standardized workflows could make BIM data more accessible and useful for everyone involved.

#### Freedom of choice in use cases

I appreciated the freedom to define our own tool and use case, as it allowed us to explore an area that we found interesting. However, I think it could have been even more educational if use cases had been assigned at an early stage and developed as part of a larger collaboration between all groups. In such a setup, each group could represent a specific discipline or stakeholder, while their tools and workflows would need to interact with those developed by other groups.

This would naturally encourage communication and coordination between teams and better reflect how real building projects are carried out. It would also create a stronger understanding of data dependencies between disciplines and highlight the importance of developing solutions that work within a larger ecosystem rather than only serving the needs of a single group. Such a setup could help students learn how different disciplines rely on one another and how BIM data can support collaboration throughout the design process.

#### Number and selection of tools

I think the number of tools used in the course was appropriate. I liked the introduction to the different tools, but I would have appreciated a more detailed introduction and additional practical examples showing how they could be applied in different situations.

### Future use of advanced OpenBIM

#### OpenBIM in the thesis

I believe OpenBIM offers significant potential for academic research, and I would be interested in incorporating OpenBIM methodologies or IFC-based workflows into my thesis. There are many opportunities to investigate how BIM data can be utilized more effectively through automation and interdisciplinary collaboration.

#### OpenBIM in professional life

I am very likely to use OpenBIM tools in my professional career if the company I work for supports and values this type of workflow. I believe OpenBIM will become increasingly important as the industry continues to move toward more integrated and data-driven design processes.

### Wrap-up: Our journey through A1–A5

Overall, I think the journey through A1–A5 was valuable and supported my understanding of both tool development and interdisciplinary collaboration. The progression of assignments helped develop the concept behind our tool while also highlighting the importance of communication between different focus areas.

However, I believe the overall guidelines for the course could have been clearer. The assignments could be described more explicitly during classes, and additional practical exercises could help students better understand the objectives and expected outcomes.

I would also have liked to see more interaction between the different focus groups. I think there is significant untapped potential in stronger collaboration between disciplines. This would shift the focus from developing a tool that only serves the needs of a single group toward creating solutions that can be integrated into a larger workflow. Such an approach would help students gain a better understanding of how other disciplines work, what information they require, and how BIM data can be structured to support collaboration across the entire design process.


# Acknowledging the use of AI
Generative AI was used for language improvements, proofreading and structuring of the written content.