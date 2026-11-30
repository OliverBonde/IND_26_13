# A5: Reflect

**Course:** 41934 Advanced Building Information Modeling (BIM)  
**Focus area:** Indoor & Energy -> Building acoustics. <br>
**Tool:** BR18 R'w Requirements checker <br>
**Case model:** `26-01-D-ARCH.ifc`, however the tool works on any IFC. <br>
**Group:** 13 <br>
**Group members:** Kean (s263857), Oliver (s215300) & Sigurd (s223468) <br>


## Introduction

[Briefly introduce the project, concept and use case.]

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