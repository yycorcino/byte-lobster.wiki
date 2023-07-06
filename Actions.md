# Actions

Actions are the core components allowing the user to insert commands into the webpage DOM tree. With a single click, users can manipulate and access various elements within the web page. Action buttons empowers users to extract data or trigger custom functionality by simply interacting with the DOM tree through this extension. Through Actions, the extension enhances the Assembly Programming experience.

With Vanilla JS and Chrome Extension API its possible to interact with the webpage DOM tree. Below is the explanation of how Byte Lobster accomplishes its functionality.

<div align="center" style="display: flex; flex-direction: column; justify-content: center; align-items: center;">
   <img src="https://github.com/yycorcino/byte-lobster/blob/media/diagram/action/action-common-diagram.png">
</div>

The image above describes all Actions requires a script injected into the webpage.

For a basic outline of the code flow:

* user interacts with popup.js
* popup.js sends a message of user input to contentScripts.js
* contentScripts.js sends a message to pageActions.js to activate DOM manipulation.

# Reset General Purpose Registers
<div align="center" style="display: flex; flex-direction: column; justify-content: center; align-items: center;">
   <img src="https://github.com/yycorcino/byte-lobster/blob/media/diagram/action/action-reset-register-diagram.png">
</div>

When the user interacts with the "Reset General Purpose Registers" button within popup.js, a message is sent to contentScripts.js to inform pageActions.js, located within the webpage, to execute the function responsible for clearing the general purpose registers. In this process, the function identifies the target registers, specifically r0 to r12, and proceeds to select each corresponding element. Subsequently, the function calls the register clear method provided by the webpage, effectively resetting the values of the general purpose registers. This mechanism ensures the proper functionality and synchronization between the user interface in the extension and the targeted elements within the webpage.

# Save Code to Text File
<div align="center" style="display: flex; flex-direction: column; justify-content: center; align-items: center;">
   <img src="https://github.com/yycorcino/byte-lobster/blob/media/diagram/action/action-save-code-download-diagram.png">
</div>

Upon user interaction with the "Save Code to Text File" button in popup.js, a message is dispatched to contentScripts.js to activate pageActions.js within the webpage. This triggers the execution of the designated function responsible for saving the code. The code is retrieved, and subsequently, a blob object is created, establishing a connection to an invisible download link. The script initiates the button press action, facilitating the automatic download of the code. This refined process ensures efficient and professional code saving functionality, providing users with a seamless experience for preserving their code in a text file.

# Keep Code and Refresh
<div align="center" style="display: flex; flex-direction: column; justify-content: center; align-items: center;">
   <img src="https://github.com/yycorcino/byte-lobster/blob/media/diagram/action/action-save-code-paste-diagram.png">
</div>

When the user engages with the "Keep Code and Refresh" button in popup.js, a message is dispatched to contentScripts.js to activate pageActions.js within the webpage. This triggers the execution of the designated function responsible for preserving the code. After the code is saved, it is encapsulated as a JSON object and transferred to contentScripts.js. Utilizing the Chrome Extension Storage API, the code is securely stored for future reference. Once the data is successfully stored, background.js is notified and awaits the subsequent refresh event to seamlessly inject the code into the refreshed webpage. This sophisticated workflow ensures professional code retention and seamless integration during the browsing session.

# Default File Name
<div align="center" style="display: flex; flex-direction: column; justify-content: center; align-items: center;">
   <img src="https://github.com/yycorcino/byte-lobster/blob/media/diagram/action/action-default-file-name-diagram.png">
</div>

When the user inputs and submits a new file name in the designated field, pressing the "Enter" key triggers a process within popup.js. This process utilizes the Chrome Extension Storage API to attempt an update of the default file name. Following the update attempt, a prompt is displayed to the user, conveying whether the update was successful or encountered an error. In the event of a successful update, the global file name is securely stored using the Chrome Extension Storage API, ensuring persistence across sessions.