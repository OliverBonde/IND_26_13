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


### Project development and previous assignment outcomes

Our project developed through the different assignments, from defining a feasible BIM tool concept to implementing the tool and reflecting on the results.

- **[A1 – Forensic BIM](../A1):** Investigation of information in an IFC model.
- **[A2 – Use Case](../A2):** Definition of the acoustic problem and intended BIM use case.
- **[A3 – Teach](../A3/README%201.md):** Development of a tutorial explaining how to turn an interest into a feasible BIM tool idea.
- **[A4A – Full tool](../A4A):** Development of our IFC-based tool for determining required R'w values according to BR18.
- **[*A4 – Starter-framework version of our tool*](../A4):** A simplified, reusable IFC data extraction script.
- **A5 – Reflect (this document):** Evaluation of our tool, feedback, learning experiences, and future applications of OpenBIM.




# Group reflection: Feedback on the tutorial

### Summary of peer feedback

We received very limited feedback on the tutorial apart from comments such as "great work", and therefore there is not much direct feedback to reflect on. However, the positive response indicated that the tutorial was easy to follow and that the functionality of the tool was communicated clearly.

### Did the tool address the identified use case?

The tool we developed ultimately addressed the core processes identified in our original use case from A2. The purpose of the tool was to assist acoustic engineers in classifying rooms, assigning room usages, and identifying the corresponding airborne sound insulation requirements according to BR18 requirements.

During development, we shifted our focus more toward the user interface and the interaction between the user and the tool. As a result, our original BPMN diagram remains relevant, but the updated version became less focused on the technical functionality of the tool itself and more focused on the interactions and decision-making processes of the user. While the implementation does not automate the entire workflow, it successfully supports the user in navigating the IFC model and identifying the relevant sound insulation requirements in a structured way.

### Advanced Building Design stage

The tool is primarily intended for use during **Stages B and C**, where the room layout is largely defined but wall configurations can still be modified. At these stages, the tool can support decision-making and help ensure that acoustic requirements are identified and considered before the design is finalized.

The tool has the greatest value when room functions have been assigned and the architectural layout is sufficiently mature to evaluate relationships between spaces. Since the tool identifies sound insulation requirements based on room usage and adjacency, it can support both architects and acoustic engineers during the detailed design process.

In **Stage D**, the tool can help review the required R'w values for the final model and identify wall separations that need further assessment. However, it cannot verify acoustic compliance because it does not evaluate the actual sound insulation of the walls. Since opportunities for design changes are more limited at this stage, it is mainly useful as a supporting quality-assurance tool.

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

- **Beginning of the course:** Before this course, my experience with BIM was fairly limited and mainly involved simple modelling. I mostly saw BIM as a way to create and view a 3D building model, rather than as a source of information that could be used for different engineering analyses. I would therefore place myself primarily at the Modeller level.

- **End of the course:** I would now place myself closer to the Analyst level, with a much better understanding of how OpenBIM and IFC data can be used beyond modelling. Through our project, I learned how information about rooms, building elements and their relationships can be extracted from an IFC model and used to identify acoustic requirements. I have also become more aware of how much the result depends on the quality and completeness of the information in the model. I still have a lot to learn about IFC and programming, but I now have a better understanding of what is possible and how to approach an IFC-based problem.

#### Remaining learning needs

I would like to learn more about the smarter ways BIM can be used in practice, beyond creating models. Examples from the course that I find particularly interesting include automated code checking, extracting quantities, checking model information and using BIM for design coordination. I also want a better understanding of how BIM coordination actually works on real projects, especially how architects, structural engineers and other disciplines exchange information, agree on requirements and handle inconsistencies between their models. Our own tool showed how important it is to know whether the information needed for a calculation is actually available and reliable.

#### Future applications of OpenBIM

I can definitely see myself using OpenBIM in my future career as a consulting engineer, either by developing new tools or improving the one we created in this course. For example, small IFC-based scripts could help automate repetitive tasks such as checking room information, extracting quantities or identifying elements that require further investigation. I also see potential in using OpenBIM to support coordination between disciplines by making it easier to access and check information without depending on one specific modelling program. Our acoustic tool is a good example of how an otherwise time-consuming task can be made easier, while still leaving the final engineering judgement to the user.

### Process of developing the tutorial

#### Relevance to future thesis work

The course has definitely broadened my understanding of what BIM, OpenBIM and IFC can be used for, and it has made me more interested in exploring these possibilities further. It has also shown me that there can be an interesting research question behind something that initially looks like a simple technical task, such as whether the necessary information is available in a model and how reliably it can be used. However, I have not yet decided what I want to focus on in my thesis, so it is difficult to say whether this course will have a direct connection to it.

#### Freedom of choice in use cases

No, I would definitely not have preferred less freedom of choice. I think the current level of freedom was appropriate because it allowed us to choose a problem we found interesting and develop our own approach to solving it. This also fits well with the iterative way of working in Agile Prototyping and Advanced Building Design, where an initial idea is developed and adjusted as new information and challenges appear. In our case, the freedom allowed us to explore an acoustic use case and adapt the tool as we learned what could realistically be done with the IFC model.

#### Number and selection of tools

Overall, I think the number of tools was appropriate. The different tools had different purposes: Bonsai helped us inspect IFC models, Python and IfcOpenShell made it possible to work with model data, and GitHub supported sharing and developing our work. I would not necessarily remove any of them, but I think it would have helped to see how they fit together in one complete workflow earlier in the course. Moving between several programs and environments can be confusing at first, and a small practical example from reading an IFC file to producing a useful result would have made the overall process easier to understand.

### Future use of advanced OpenBIM

#### OpenBIM in the thesis

At this point, I cannot say for certain whether I will use OpenBIM tools in my thesis, since I have not decided on a topic yet. If I choose a subject related to BIM, digital design processes or the use of building data, it would be a natural opportunity to use IFC and perhaps develop or apply an OpenBIM tool. If the thesis takes a different, more theoretical direction, OpenBIM might be less relevant. Either way, I now know more about the possibilities available if a suitable problem comes up.

#### OpenBIM in professional life

I think it is very likely that I will use OpenBIM tools in my professional life over the next ten years. As a consulting engineer, there are many repetitive tasks involving building information that could potentially be made more efficient through automation. Our own tool demonstrated this by making it easier to identify the required R'w values between rooms instead of having to check each room combination manually against the BR18 requirements. I do not expect these tools to replace engineering judgement, but I can see them being useful for reducing routine work and allowing engineers to spend more time on assessing the results and making design decisions.

### Wrap-up: Journey through A1–A5

Looking back at A1–A5, I think the biggest change has been in how I understand and approach BIM. In A1, we investigated whether information in a model matched other project documentation. In A2, we identified a specific problem and developed a use case, while A3 made us think about how to communicate our approach to others. In A4, we turned the idea into a working tool, and A5 has given us the opportunity to reflect on what we learned from that process.

What I found particularly valuable was seeing how an IFC model can be used for much more than visualization. At the same time, developing the acoustic tool made it clear that automation depends on having the right information, and that not every decision can or should be made automatically. Our tool can identify required sound insulation values, but it cannot determine whether a wall actually meets those requirements. For me, that is an important lesson from the course: the value of OpenBIM is not only in what can be automated, but also in understanding the data, its limitations and how it can support better engineering decisions.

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