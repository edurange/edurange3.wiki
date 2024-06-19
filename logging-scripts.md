### Log Collection
#### 2024-03-24

#### scripts
[start_ttylog.sh](https://github.com/edurange/edurange-flask/blob/master/scenarios/global_scripts/start_ttylog.sh)
initial script that runs and starts the logging processes behind each users log in session.

[ttylog](https://github.com/edurange/edurange-flask/blob/master/scenarios/global_scripts/ttylog)
reads bytes from the users ssh session and records them in a file, appending a timestamp to any instance of `\r\n`

[analyze.py](https://github.com/edurange/edurange-flask/blob/master/scenarios/global_scripts/analyze.py)
parses escape sequences from the output of `ttylog`. This includes not just filtering
character attributes but recreating text from actions such as
* cursor movement
* backspace/line clears (ctrl-l)
 
after decoding, this script identifies features and write them to csv a file.

csv fields:
```
    id -> edulog:{starting_timestamp}:{index_in_csv}
    node
    timestamp
    current_working_directory
    command
    output
    user_prompt
```

[milestone-lbl.pl](https://github.com/edurange/edurange-flask/blob/master/scenarios/global_scripts/milestone-lbl.pl#L1)
uses milestones for a specific node and checks for completetion, generating a new csv file
with an additional column that indicates whether that line attempted, completed or was unrelated 
to any milestones for the current node. Unsure how well this works currently given that we have all the logging moved onto one
docker container or *node*. 

milestones are specified by a list of regex patterns. currently one of our goals is changing this to
a system that defines milestones in `yml`.
[https://github.com/edurange/edurange-flask/tree/staging-logs/new-log-testing](https://github.com/edurange/edurange-flask/tree/staging-logs/new-log-testing)


#### analyze.py breakdown
##### main functions
[decode](https://github.com/edurange/edurange-flask/blob/b7d795781f6e2fb18ece5fc914c3b375167d0d12/scenarios/global_scripts/analyze.py#L80)
- parses escape sequences
- handles some edge cases for the user prompt (requires searching for the prompt)
- identifies/removes timestamps added by ttylog that are not associated with a command.
this happens when the user is in an interactive command such as `man` or `vim` and presses the enter key.
- returns a list of decoded strings

[get_ttylog_lines_from_file](https://github.com/edurange/edurange-flask/blob/b7d795781f6e2fb18ece5fc914c3b375167d0d12/scenarios/global_scripts/analyze.py#L53)
- reads data from file
- tracks number of bytes read
- removes carriage returns that appear at the end of the line
- removes escaped double quotes with quotes
- returns data from the file as a list of strings as well as the number of bytes read
 
[get_ttylog_lines_to_decode](https://github.com/edurange/edurange-flask/blob/b7d795781f6e2fb18ece5fc914c3b375167d0d12/scenarios/global_scripts/analyze.py#L331)
- loops over lines read from file, *searching for prompts* until 2 have been found
and returns the data inbetween those 2 prompts
- for some reason the lines from file are reversed before being iterated over. I don't see
the benefit in this and instead it can cause output to differ when running this script on a ttylog 
after the fact (useful when debugging).

[main](https://github.com/edurange/edurange-flask/blob/b7d795781f6e2fb18ece5fc914c3b375167d0d12/scenarios/global_scripts/analyze.py#L697)

- behaves differently on first iteration
    * does not read from file (this is done once before loop)
    * does not write to csv

```mermaid
flowchart LR
    
    1(get_ttylog_lines_from_file)
    2(get_ttylog_lines_to_decode)
    3(decode)
    4(back to main)
    1 --> 2
    2 --> 3
    3 --> 4
```
- iterate over decoded lines, setting a flag if a prompt is found in line 
- if line contains a prompt, sets a flag to mark that that line contains `input`
- if is input we write the previous `record` to the csv file.
We then start parsing the fields on that line and placing them in a `dict`, leaving output as an empty string.
- any line that does not contain a prompt is assumed as output and added to the output field of current `record`

I think the order of operations here are confusing for a few reasons. We are searching for
users prompt in 3 different places: `get_ttylog_lines_to_decode`, `decode`, `main`.
we are handling the writing of one `record` and the parsing of the next `record` at the same time (same iteration).
ex: if a prompt is found on line 0, and the second on line 4, on the 5th iteration we will write the `record`
composed of lines 0-3 and then start parsing line 4 into fields such as prompt, timestamp, cmd. I think this strategy
along with the way output is being assumed and added to the `record` line by line is error-prone.

possible order of operations:

```mermaid
flowchart LR
    1(read_from_file)
    2(decode)
    3(identify_two_prompts)
    4(disassemble_into_features)
    5(write_to_csv)
    1 --> 2
    2 --> 3
    3 --> 4
    4 --> 5
```
`identify_two_prompts` would be very similar to `get_ttylog_lines_to_decode` except
the order in which it is called.
