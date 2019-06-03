# autoload.pm
This file is automatically loaded from ~/.config/nedit.ng directory at startup and it contains user defined macro subroutines. These subroutines can be used in all macro commands.
## xterm_csh <command>
Open xterm terminal and execute first argument in a csh shell. If first argument does not exist or is an empty string an interactive csh terminal window is started. Macro remains running until the xterm is closed.

    define xterm_csh {
        # first argument is command to be executed 
        command = $1

        # allow execution with line selection by removing newline from the end of the command
        last_char = get_character($selection_end - 1)
        if ( last_char == "\n") {
            command = replace_substring( command, $selection_end - 1 - $selection_start, $selection_end, "" )
        }
    
        # if multiline command support is really wanted, replace following code lines with uncommented next line
        #command = replace_in_string( command, "\\n", ";", "regex", "copy" )
        if ( search_string( command, "\\n", 0 , "regex" ) > -1 ) {
            dialog("Newline not allowed in xterm_csh command")
            return
        }

        # single quotes in command must be replaced with a sequence of single quote, double quoted signle quote, single quote
        command = replace_in_string( command, "'", "'\"'\"'", "literal", "copy" )
    
        term     = "xterm"                    # actual terminal command
        title    = " -T \"nedit xterm_csh\""  # title definition for the terminal
        geometry = " -geometry 260x70"        # width and height
        execute  = " -e csh -fc "             # executing csh command without sourcing users .cshrc
        wait     = "; echo press enter;$<"    # additional prompt to require user input for closing terminal
    
        if ( command == "" ) {
            # empty command so open a terminal
            shell_command(term title geometry, "")
        } else {
            # execute command in a terminal window and wait for <enter> from user
            shell_command(term title geometry execute "'" command wait "'" , "")
        }
    }

# Macro commands
## xterm_csh command execution
Run selected single line text with xterm_csh subroutine, or prompt for a command to be executed

    if ( get_selection() != "" ) {
      xterm_csh(get_selection())
    } else {
      command = string_dialog("Give semicolon separated commands to be executed in xterm")
      xterm_csh(command)
    }

## multiline selection to be executed with xterm_csh 
Replace newline characters with semicolon in selected text and execute with xterm_csh

    lines=get_selection()
    command = replace_in_string( lines, "\n", ";", "regex", "copy" )
    xterm_csh(command)

