Welcome to the 4.1_minishell wiki!

### **Suggested Approach for Minishell Parsing**:

1.  **Start with Recursive Descent**:
    
    *   Implement the basic components of the shell (commands, arguments, pipes, redirection) using recursive descent parsing.
    *   Define a **grammar** for the shell commands:
        
        ```bash
        command    -> command_name [arguments] [pipe command]
        pipe_command -> command '|' pipe_command | command
        ```
        
2.  **Use LL Parsing Concepts for Simplicity**:
    
    *   Use LL parsing for **predictive parsing** of the simple constructs (e.g., matching command names and arguments).
    *   Handle **pipes** and **redirections** using specific rules in your recursive descent.
    
3.  **Add Precedence Climbing for Logical Operators (optional) (BONUS PART IF IMPLEMENTING)**:
    
    *   If your minishell needs to support logical operators like `&&` or `||`, you can integrate **precedence climbing** to evaluate the precedence of these operators when parsing expressions in conditional commands.

---

### **Conclusion**:

For your **minishell** project, a **recursive descent parser** based on **LL parsing principles** will likely be the most straightforward and efficient approach. It will handle the basic shell command syntax, pipes, redirection, and arguments with ease. You can add **precedence climbing** for handling operator precedence if necessary, but an **LR** or **PEG parser** would be overkill for the relatively simple needs of a minishell.

### **Requirements to do parsing**:
- Tokenization/Lexical Analysis
- Abstract Syntax Tree (AST)

# UPDATE: 
- for the mandatory part, an AST is not compulsory, you can do a pseudo-AST with a custom linked list data structure (t_cmd)
