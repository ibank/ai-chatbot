<script lang="ts">
  import { onMount } from 'svelte';
  import type { Message } from '$lib/types';

  let messages: Message[] = [];
  let inputMessage = '';
  let isLoading = false;
  let chatContainer: HTMLDivElement;

  // 메시지 전송 함수
  async function sendMessage() {
    if (!inputMessage.trim() || isLoading) return;

    const userMessage: Message = {
      role: 'user',
      content: inputMessage
    };

    messages = [...messages, userMessage];
    inputMessage = '';
    isLoading = true;

    // AI 응답 준비
    const assistantMessage: Message = {
      role: 'assistant',
      content: ''
    };
    messages = [...messages, assistantMessage];

    try {
      const response = await fetch('/api/chat', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          messages: messages.filter(m => m.content) // 빈 메시지 제외
        })
      });

      if (!response.body) throw new Error('No response body');

      const reader = response.body.getReader();
      const decoder = new TextDecoder();

      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        const chunk = decoder.decode(value);
        const lines = chunk.split('\n');

        for (const line of lines) {
          if (line.startsWith('data: ')) {
            const data = line.slice(6);
            if (data === '[DONE]') continue;

            try {
              const parsed = JSON.parse(data);
              // 마지막 메시지(AI 응답)에 내용 추가
              messages[messages.length - 1].content += parsed.content;
              messages = messages; // Svelte 반응성 트리거
              scrollToBottom();
            } catch (e) {
              // JSON 파싱 에러 무시
            }
          }
        }
      }
    } catch (error) {
      console.error('Error:', error);
      messages[messages.length - 1].content = '죄송합니다. 오류가 발생했습니다.';
      messages = messages;
    } finally {
      isLoading = false;
    }
  }

  // 자동 스크롤
  function scrollToBottom() {
    setTimeout(() => {
      if (chatContainer) {
        chatContainer.scrollTop = chatContainer.scrollHeight;
      }
    }, 0);
  }

  // Enter 키로 전송
  function handleKeydown(event: KeyboardEvent) {
    if (event.key === 'Enter' && !event.shiftKey) {
      event.preventDefault();
      sendMessage();
    }
  }

  onMount(() => {
    scrollToBottom();
  });
</script>

<main class="container">
	<div class="chat-wrapper">
		<header>
			<h1>🤖 AI 챗봇</h1>
			<p>OpenAI gpt-4-turbo로 구동되는 대화형 AI 어시스턴트</p>
		</header>

		<div class="chat-container" bind:this={chatContainer}>
			{#if messages.length === 0}
				<div class="welcome">
					<h2>👋 안녕하세요!</h2>
					<p>무엇을 도와드릴까요? 궁금한 것을 물어보세요.</p>
				</div>
			{/if}

			{#each messages as message, i}
				<div class="message {message.role}">
					<div class="avatar">
						{#if message.role === 'user'}
							👤
						{:else}
							🤖
						{/if}
					</div>
					<div class="content">
						<div class="text">{message.content}</div>
					</div>
				</div>
			{/each}

			{#if isLoading && messages[messages.length - 1]?.content === ''}
				<div class="typing-indicator">
					<span></span>
					<span></span>
					<span></span>
				</div>
			{/if}
		</div>

		<form class="input-container" on:submit|preventDefault={sendMessage}>
			<textarea
				bind:value={inputMessage}
				on:keydown={handleKeydown}
				placeholder="메시지를 입력하세요... (Shift+Enter로 줄바꿈)"
				rows="1"
				disabled={isLoading}
			/>
			<button type="submit" disabled={isLoading || !inputMessage.trim()}>
				{isLoading ? '⏳' : '📤'}
			</button>
		</form>
	</div>
</main>

<style>
	.container {
		max-width: 800px;
		margin: 0 auto;
		padding: 20px;
		height: 100vh;
		display: flex;
		flex-direction: column;
		box-sizing: border-box;
	}

	.chat-wrapper {
		display: flex;
		flex-direction: column;
		height: 100%;
		background: white;
		border-radius: 12px;
		box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
		overflow: hidden;
	}

	header {
		padding: 20px;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		text-align: center;
	}

	header h1 {
		margin: 0;
		font-size: 1.8rem;
	}

	header p {
		margin: 8px 0 0;
		opacity: 0.9;
		font-size: 0.9rem;
	}

	.chat-container {
		flex: 1;
		overflow-y: auto;
		padding: 20px;
		background: #f7f7f7;
		min-height: 0;
		box-sizing: border-box;
	}

	.welcome {
		text-align: center;
		padding: 40px 20px;
		color: #666;
	}

	.welcome h2 {
		margin: 0 0 10px;
		color: #333;
	}

	.message {
		display: flex;
		gap: 12px;
		margin-bottom: 20px;
		animation: fadeIn 0.3s ease-in;
	}

	.message.user {
		flex-direction: row-reverse;
	}

	.avatar {
		font-size: 2rem;
		width: 40px;
		height: 40px;
		display: flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.content {
		max-width: 70%;
		min-width: 0;
		word-break: break-word;
		overflow-wrap: break-word;
	}

	.message.user .content {
		background: #667eea;
		color: white;
		border-radius: 18px 18px 4px 18px;
	}

	.message.assistant .content {
		background: white;
		color: #333;
		border-radius: 18px 18px 18px 4px;
		box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
	}

	.text {
		padding: 12px 16px;
		line-height: 1.5;
		word-wrap: break-word;
	}

	.typing-indicator {
		display: flex;
		gap: 6px;
		padding: 20px;
	}

	.typing-indicator span {
		width: 8px;
		height: 8px;
		background: #999;
		border-radius: 50%;
		animation: bounce 1.4s infinite ease-in-out;
	}

	.typing-indicator span:nth-child(1) {
		animation-delay: -0.32s;
	}

	.typing-indicator span:nth-child(2) {
		animation-delay: -0.16s;
	}

	.input-container {
		display: flex;
		gap: 10px;
		padding: 20px;
		background: white;
		border-top: 1px solid #e0e0e0;
	}

	textarea {
		flex: 1;
		padding: 12px 16px;
		border: 2px solid #e0e0e0;
		border-radius: 24px;
		font-family: inherit;
		font-size: 1rem;
		resize: none;
		max-height: 120px;
		transition: border-color 0.2s;
	}

	textarea:focus {
		outline: none;
		border-color: #667eea;
	}

	textarea:disabled {
		background: #f5f5f5;
		cursor: not-allowed;
	}

	button {
		width: 48px;
		height: 48px;
		border: none;
		background: #667eea;
		color: white;
		border-radius: 50%;
		font-size: 1.2rem;
		cursor: pointer;
		transition: all 0.2s;
		flex-shrink: 0;
	}

	button:hover:not(:disabled) {
		background: #5568d3;
		transform: scale(1.05);
	}

	button:disabled {
		background: #ccc;
		cursor: not-allowed;
		transform: none;
	}

	@keyframes fadeIn {
		from {
			opacity: 0;
			transform: translateY(10px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@keyframes bounce {
		0%,
		80%,
		100% {
			transform: scale(0);
		}
		40% {
			transform: scale(1);
		}
	}

	/* 스크롤바 스타일링 */
	.chat-container::-webkit-scrollbar {
		width: 8px;
	}

	.chat-container::-webkit-scrollbar-track {
		background: #f1f1f1;
	}

	.chat-container::-webkit-scrollbar-thumb {
		background: #888;
		border-radius: 4px;
	}

	.chat-container::-webkit-scrollbar-thumb:hover {
		background: #555;
	}

	/* Firefox 스크롤바 스타일링 */
	.chat-container {
		scrollbar-width: thin;
		scrollbar-color: #888 #f1f1f1;
	}

	/* 모바일 반응형 디자인 */
	@media (max-width: 768px) {
		.container {
			padding: 10px;
		}

		.chat-wrapper {
			border-radius: 0;
			box-shadow: none;
		}

		header h1 {
			font-size: 1.5rem;
		}

		header p {
			font-size: 0.85rem;
		}

		.chat-container {
			padding: 15px;
		}

		.content {
			max-width: 85%;
		}

		.message {
			gap: 10px;
		}

		.avatar {
			width: 32px;
			height: 32px;
			font-size: 1.5rem;
		}

		.input-container {
			padding: 15px;
		}

		textarea {
			padding: 10px 14px;
			font-size: 0.95rem;
		}

		button {
			width: 44px;
			height: 44px;
			font-size: 1.1rem;
		}
	}

	@media (max-width: 480px) {
		.container {
			padding: 0;
			max-width: 100%;
		}

		header {
			padding: 15px;
		}

		header h1 {
			font-size: 1.3rem;
		}

		.chat-container {
			padding: 10px;
			gap: 15px;
		}

		.content {
			max-width: 90%;
		}

		.text {
			padding: 10px 14px;
			font-size: 0.95rem;
		}

		.input-container {
			padding: 10px;
			gap: 8px;
		}

		textarea {
			padding: 8px 12px;
			font-size: 0.9rem;
			border-radius: 20px;
		}

		button {
			width: 40px;
			height: 40px;
			font-size: 1rem;
		}
	}

	/* 태블릿 가로 모드 */
	@media (min-width: 769px) and (max-width: 1024px) {
		.container {
			max-width: 90%;
		}
	}

	/* 큰 화면 */
	@media (min-width: 1440px) {
		.container {
			max-width: 1000px;
		}
	}

	/* 안전 영역 대응 (iPhone X 이상) */
	@supports (padding: max(0px)) {
		.container {
			padding-left: max(20px, env(safe-area-inset-left));
			padding-right: max(20px, env(safe-area-inset-right));
		}

		@media (max-width: 480px) {
			.input-container {
				padding-bottom: max(10px, env(safe-area-inset-bottom));
			}
		}
	}
</style>
