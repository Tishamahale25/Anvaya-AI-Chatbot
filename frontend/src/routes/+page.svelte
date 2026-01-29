<script>
  let userInput = "";
  /**
	 * @type {any[] | null | undefined}
	 */
  let messages = [];

  async function sendMessage() {
    if (!userInput.trim()) return;
    // @ts-ignore
    messages = [...messages, { text: userInput, sender: "user" }];
    const currentQuery = userInput;
    userInput = "";

    try {
      const res = await fetch("http://127.0.0.1:8000/ask", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ query: currentQuery }),
      });
      if (!res.ok) throw new Error("Network error");

      const data = await res.json();
      const formatted = `
      <div class="sanskrit-text">${data.shloka}</div>
      <div class="italic text-amber-900">${data.meaning}</div>
      <div class="mt-2">${data.answer}</div>
      <div class="text-sm mt-1 text-amber-800">📖 ${data.source}</div>
      `;
      messages = [...messages, { text: formatted, sender: "bot" }];
    } catch (e) {
      messages = [
        ...messages,
        { text: "🙏 Sorry, there was an error reaching the spiritual engine.", sender: "bot" },
      ];
    }
  }

  /**
	 * @param {{ key: string; }} event
	 */
  function handleKey(event) {
    if (event.key === "Enter") sendMessage();
  }
</script>

<main class="flex flex-col items-center justify-center">
  <div class="chat-box bg-[#ffedd5] border-4 border-[#d97706] shadow-2xl rounded-3xl p-6 w-[650px] h-[450px] flex flex-col justify-between backdrop-blur-md bg-opacity-90">
    <div class="overflow-y-auto space-y-3 flex-1 px-2">
      {#each messages as msg}
        <div class="message {msg.sender === 'user' ? 'user-message' : 'bot-message'}">
          {@html msg.text.replace(/\n/g, "<br>")}
        </div>
      {/each}
    </div>

    <div class="flex items-center mt-4">
      <input
        type="text"
        bind:value={userInput}
        placeholder="Ask something spiritual... (e.g., Who is Krishna?)"
        on:keypress={handleKey}
        class="flex-1 p-3 rounded-l-xl border border-[#f59e0b] focus:ring focus:ring-amber-300 outline-none"
      />
      <button
        on:click={sendMessage}
        class="bg-[#f97316] text-white px-6 py-3 rounded-r-xl hover:bg-[#ea580c] transition-all"
      >
        Ask
      </button>
    </div>
  </div>
</main>

<style>
  .message {
    padding: 10px;
    border-radius: 10px;
    max-width: 85%;
    word-wrap: break-word;
  }
  .user-message {
    background: #fde68a;
    align-self: flex-end;
    margin-left: auto;
  }
  .bot-message {
    background: #fff7ed;
    border-left: 4px solid #d97706;
    align-self: flex-start;
  }
  .sanskrit-text {
    font-family: "Noto Sans Devanagari", serif;
    font-size: 1.1rem;
    color: #b45309;
  }
</style>
