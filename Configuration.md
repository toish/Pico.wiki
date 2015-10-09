# Configuration
#### Make Pico yours

When you run pico for the first time, it will create a file in your home directory called ".pico_config". This file is a simple way to change how the Pico interpreter works. For example, to change the prompt in interactive mode, try this:

```
interactive {
	prompt       = "Your New Prompt Here"
	launch_text  = off
	list_modules = on
}
```

Run or restart Pico in interactive mode, you should see your new prompt! Play around with the other values to suit your needs.