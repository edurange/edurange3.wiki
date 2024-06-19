# Creating An EDURange Scenario

>This is a draft guide for creating a new scenario for the EDURange Framework

The template files for creating a new scenario can be found in `edurange-flask/scenarios/dev/scenario_template_files`

The template files are:

- container_name.tf.json
- milestones.txt
- network.tf.json
- questions.yaml
- README
- scenario_name.json
- scenario_name.yaml

---

### container_name.tf.json

An instance of `container_name.tf.json` must be made for each container is the scenario.

Necessary replacements:
	- replace `container_name` in the file name with the name of the specific container (default: `nat`)
	- replace every instance of `|cName|` in the files with the container name (default: `nat`)
	- replace `|hostname|` with the container hostname
	- replace `|image path|` with the container image path from dockerhub

---

### milestones.txt

The `milestones.txt` file contains information on the milestones related to the scenario questions to track student progress and learning. This file does not require content for the scenario to function.

---

### network.tf.json

The `network.tf.json` file contains information on how the network for the scenario is organized.
In most cases it can be left unchanged.

---

### questions.yaml

The `questions.yaml` contains the questions for students to respond to while completing the scenario.

Information:
	- The `Question` field contains the text of the question
	- The `Value` sub-field contains the correct answer to the question that will be used to check answers
	- The `Points` sub-field contains the number of points that the question is worth as a string
	- The `Points` field contains the number of points that the question is worth as a number

---

### README

The `README` file contains information about the scenario. The scenario will function without this file being edited.

Information:
	- replace `Scenario_name` with the name of the scenario
	- add other information about the scenario

---

### scenario_name.json

The `scenario_name.json` file contains information necessary on what scripts to run when creating the scenario.

Necessary replacements:
	- replace `scenario_name` in the file name with the name of the scenario
	- create an element in the `"containers"` list for each container in the scenario
	- replace each instance of `|container name|` with the name of one container in the scenario
	- place files and scripts in the respective lists (`"global_files"`, `"system_files"`, `"user_files"`) depending on placement or execution

---

### scenario_name.yaml

The `scenario_name.yaml` file contains information about the scenario. This file is not currently used. The contents do not require editing for the scenario to function.

Replacements:
	- replace `scenario_name` in the file name with the name of the scenario

---
