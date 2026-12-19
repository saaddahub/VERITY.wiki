# Administrator Rights

Verity runs as a standard user. A few changes apply to the **whole PC**, so the service accepts them only when the app runs as administrator:

- network levels (QoS and firewall rules) on the **Network** screen;
- the network test, which changes a PC-wide setting while it runs;
- process rules on the **Processes** screen;
- applying catalog changes for the whole PC from **Changes**.

When you try one of these without admin rights, Verity shows:

> changing this for the whole PC needs Verity run as administrator

and, from 0.1.1, a **Restart as administrator** button under it. Click it, accept the Windows prompt, and Verity reopens with admin rights. Try the change again.

On **0.1.0** there is no button. Close Verity, right-click its shortcut and choose **Run as administrator**, or update to 0.1.1 or later.

If clicking the button does nothing, the Windows prompt may be behind other windows; check the taskbar. If the prompt is refused or the account has no admin rights, the change cannot be made.
