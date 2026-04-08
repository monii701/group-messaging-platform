import React, { useState } from "react";

// Message component
const Message = ({ sender, text }) => (
  <div style={{ margin: "8px 0" }}>
    <strong>{sender}: </strong>
    <span>{text}</span>
  </div>
);

// ChatRoom component
const ChatRoom = () => {
  const [messages, setMessages] = useState([
    { sender: "Alice", text: "Hey everyone!" },
    { sender: "Bob", text: "Hi Alice!" },
  ]);
  const [newMessage, setNewMessage] = useState("");
  const [username, setUsername] = useState("Guest");

  const sendMessage = () => {
    if (newMessage.trim() === "") return;
    const updatedMessages = [
      ...messages,
      { sender: username, text: newMessage },
    ];
    setMessages(updatedMessages);
    setNewMessage("");
  };

  return (
    <div style={{ width: "400px", margin: "auto", padding: "20px", border: "1px solid #ccc" }}>
      <h2>Group Chat</h2>

      {/* Username input */}
      <div style={{ marginBottom: "10px" }}>
        <input
          type="text"
          placeholder="Enter your name"
          value={username}
          onChange={(e) => setUsername(e.target.value)}
        />
      </div>

      {/* Messages */}
      <div style={{ height: "200px", overflowY: "scroll", border: "1px solid #ddd", padding: "10px" }}>
        {messages.map((msg, index) => (
          <Message key={index} sender={msg.sender} text={msg.text} />
        ))}
      </div>

      {/* Message input */}
      <div style={{ marginTop: "10px" }}>
        <input
          type="text"
          placeholder="Type a message..."
          value={newMessage}
          onChange={(e) => setNewMessage(e.target.value)}
          style={{ width: "70%" }}
        />
        <button onClick={sendMessage} style={{ marginLeft: "10px" }}>
          Send
        </button>
      </div>
    </div>
  );
};

export default ChatRoom;
