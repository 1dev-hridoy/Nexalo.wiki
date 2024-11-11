<h1>Nexalo - Advanced Telegram Bot</h1>

<p>Welcome to the Nexalo wiki! This page provides comprehensive information about setting up, configuring, and using the Nexalo Telegram bot.</p>

<h2>Table of Contents</h2>
<ul>
  <li><a href="#features">Features</a></li>
  <li><a href="#prerequisites">Prerequisites</a></li>
  <li><a href="#installation">Installation</a></li>
  <li><a href="#configuration">Configuration</a></li>
  <li><a href="#command-structure">Command Structure</a></li>
  <li><a href="#creating-commands">Creating Commands</a></li>
  <li><a href="#database-setup">Database Setup</a></li>
  <li><a href="#contributing">Contributing</a></li>
  <li><a href="#license">License</a></li>
  <li><a href="#support">Support</a></li>
</ul>

<h2 id="features">Features</h2>
<ul>
  <li>🛡️ Advanced group moderation (kick, ban, mute, warn)</li>
  <li>🎵 Music and video downloads</li>
  <li>🎮 Fun commands and games</li>
  <li>🔧 Utility functions</li>
  <li>📊 MongoDB integration for data persistence</li>
  <li>⚡ Fast and efficient command handling</li>
</ul>

<h2 id="prerequisites">Prerequisites</h2>
<ul>
  <li>Node.js v16.x or higher</li>
  <li>MongoDB v4.x or higher</li>
  <li>A Telegram Bot Token (get it from @BotFather)</li>
  <li>Basic knowledge of JavaScript/Node.js</li>
</ul>

<h2 id="installation">Installation</h2>
<ol>
  <li>Clone the repository:
    <pre><code>git clone https://github.com/1dev-hridoy/Nexalo.git
cd nexalo</code></pre>
  </li>
  <li>Install dependencies:
    <pre><code>npm install</code></pre>
  </li>
  <li>Rename example.env to .env in the root directory and fill in your details:
    <pre><code>BOT_TOKEN=YOUR_BOT_TOKEN
OWNER_ID=OWNER_ID_HERE
ADMIN_IDS=comma_separated_admin_ids
MONGODB_URI=YOUR_MONGODB_URI</code></pre>
  </li>
  <li>Start the bot:
    <pre><code>npm start</code></pre>
  </li>
</ol>

<h2 id="configuration">Configuration</h2>
<p>The bot uses environment variables for configuration. Create a .env file with the following variables:</p>
<ul>
  <li>BOT_TOKEN: Your Telegram bot token</li>
  <li>MONGODB_URI: MongoDB connection string</li>
  <li>OWNER_ID: Your Telegram user ID (for owner-only commands)</li>
</ul>

<h2 id="command-structure">Command Structure</h2>
<p>Commands should be created in the commands directory with the following structure:</p>
<pre><code>module.exports = {
  name: 'commandname',
  adminOnly: false,
  ownerOnly: false,
  category: 'Category',
  description: 'Command description',
  guide: 'How to use the command',
  execute: async (bot, msg, args) => {
    // Command logic here
  }
};</code></pre>

<h3>Command Properties</h3>
<ul>
  <li>name: Command name (without the / prefix)</li>
  <li>adminOnly: Whether the command requires admin privileges</li>
  <li>ownerOnly: Whether the command is restricted to bot owner</li>
  <li>category: Command category for help menu organization</li>
  <li>description: Brief description of what the command does</li>
  <li>guide: Usage instructions</li>
  <li>execute: Async function containing command logic</li>
</ul>

<h2 id="creating-commands">Creating Commands</h2>
<p>Here's a step-by-step guide to creating new commands:</p>
<ol>
  <li>Create a new file in the commands directory:
    <pre><code>// commands/hello.js
module.exports = {
  name: 'hello',
  adminOnly: false,
  ownerOnly: false,
  category: 'Fun',
  description: 'Sends a greeting',
  guide: 'Use /hello to receive a greeting',
  execute: async (bot, msg, args) => {
    await bot.sendMessage(msg.chat.id, 'Hello! 👋');
  }
};</code></pre>
  </li>
  <li>The command will be automatically loaded by the bot.</li>
</ol>

<h3>Advanced Command Example</h3>
<p>Here's an example of a more complex command with argument handling and error checking:</p>
<pre><code>// commands/remind.js
module.exports = {
  name: 'remind',
  adminOnly: false,
  ownerOnly: false,
  category: 'Utility',
  description: 'Set a reminder',
  guide: 'Use /remind &lt;time&gt; &lt;message&gt;',
  execute: async (bot, msg, args) => {
    if (args.length &lt; 2) {
      return bot.sendMessage(msg.chat.id, 'Please provide time and message');
    }

    const time = parseInt(args[0]);
    const message = args.slice(1).join(' ');

    if (isNaN(time)) {
      return bot.sendMessage(msg.chat.id, 'Please provide a valid time in minutes');
    }

    setTimeout(() => {
      bot.sendMessage(msg.chat.id, `Reminder: ${message}`);
    }, time * 60000);

    await bot.sendMessage(msg.chat.id, `Reminder set for ${time} minutes from now`);
  }
};</code></pre>

<h2 id="database-setup">Database Setup</h2>
<p>The bot uses MongoDB for data persistence. Here's how to set up your database:</p>
<ol>
  <li>Create a MongoDB database</li>
  <li>Set up collections:
    <ul>
      <li>warnings: Store user warnings</li>
      <li>settings: Store group settings</li>
      <li>userdata: Store user-specific data</li>
    </ul>
  </li>
</ol>

<h3>Database Schema Examples</h3>
<p>Warnings Collection:</p>
<pre><code>{
  userId: String,
  username: String,
  chatId: String,
  reason: String,
  timestamp: Date
}</code></pre>

<p>Settings Collection:</p>
<pre><code>{
  chatId: String,
  welcomeMessage: String,
  antiSpam: Boolean,
  maxWarnings: Number
}</code></pre>

<h2 id="contributing">Contributing</h2>
<ol>
  <li>Fork the repository</li>
  <li>Create your feature branch</li>
  <li>Commit your changes</li>
  <li>Push to the branch</li>
  <li>Open a pull request</li>
</ol>

<h3>Coding Standards</h3>
<ul>
  <li>Use ES6+ features</li>
  <li>Maintain consistent error handling</li>
  <li>Add comments for complex logic</li>
  <li>Follow the existing command structure</li>
  <li>Test thoroughly before submitting</li>
</ul>

<h2 id="license">License</h2>
<p>This project is licensed under the MIT License - see the LICENSE file for details.</p>

<h2 id="support">Support</h2>
<p>If you need help or have questions:</p>
<ul>
  <li>Open an issue on GitHub</li>
  <li>Contact the bot owner through Telegram</li>
  <li>Check the Wiki for additional documentation</li>
</ul>

<h3>Contact Options</h3>
<table>
  <tr>
    <th>Platform</th>
    <th>Contact</th>
  </tr>
  <tr>
    <td>Discord</td>
    <td>Eliana Support Server</td>
  </tr>
  <tr>
    <td>Telegram</td>
    <td>BD_NOOBRA</td>
  </tr>
  <tr>
    <td>Instagram</td>
    <td>HridoyCode</td>
  </tr>
  <tr>
    <td>YouTube</td>
    <td>Hridoy Code</td>
  </tr>
</table>

<p>Made with ❤️ by Hridoy</p>