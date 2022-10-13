The main idea of library is to wrap low-level info, such as calling conventions, context saving, trampoline creation, to high-level constructions with the same interface on any platform(Linux/Windows/MacOS) and at the same time maintain the safety of actions.

Also, library allows to use state bound callbacks, without creating global state.

All hooks automatically wrap any calling convention on x86. 

But despite this, library still allows you to access low-level info, such as processor registers, or return address.

Also you are allowed control most aspects of low-level operations using compile time options.