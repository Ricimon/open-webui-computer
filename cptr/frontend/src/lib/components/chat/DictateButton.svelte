<script lang="ts">
	import { t } from '$lib/i18n';
	import { toast } from 'svelte-sonner';
	import { sttConfigured, voiceModeSttMode } from '$lib/stores/audio';
	interface Props {
		ontext: (text: string) => void;
	}
	let { ontext }: Props = $props();

	let recording = $state(false);
	let transcribing = $state(false);
	let recognition: any = null;
	let mediaRecorder: MediaRecorder | null = null;
	let mediaStream: MediaStream | null = null;
	let mediaChunks: BlobPart[] = [];

	const active = $derived(recording || transcribing);

	function chooseDictationMimeType(): string {
		if (typeof MediaRecorder === 'undefined') return '';
		for (const type of ['audio/webm;codecs=opus', 'audio/webm', 'audio/mp4']) {
			if (MediaRecorder.isTypeSupported?.(type)) return type;
		}
		return '';
	}

	async function startDictation() {
		const SpeechRecognition =
			(window as any).SpeechRecognition || (window as any).webkitSpeechRecognition;
		// The audio settings' speech recognition mode decides the recognizer:
		// "provider" means only the configured STT API (local capture +
		// /api/audio/transcribe), never the Web Speech API; "browser" uses the
		// Web Speech API when present and falls back to the provider otherwise.
		if ($voiceModeSttMode !== 'provider' && SpeechRecognition) {
			recognition = new SpeechRecognition();
			recognition.continuous = true;
			recognition.interimResults = false;
			recognition.lang = navigator.language || 'en-US';

			recognition.onresult = (event: any) => {
				const last = event.results[event.results.length - 1];
				if (last.isFinal) {
					ontext(last[0].transcript);
				}
			};

			recognition.onerror = () => {
				recording = false;
				recognition = null;
			};

			recognition.onend = () => {
				recording = false;
				recognition = null;
			};

			recognition.start();
			recording = true;
			return;
		}

		// Local capture + the configured STT provider (/api/audio/transcribe).
		if (!$sttConfigured) {
			alert($t('chat.dictate.unsupported'));
			return;
		}
		if (!navigator.mediaDevices?.getUserMedia || typeof MediaRecorder === 'undefined') {
			alert($t('chat.dictate.unsupported'));
			return;
		}
		try {
			const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
			const mimeType = chooseDictationMimeType();
			const recorder = new MediaRecorder(stream, mimeType ? { mimeType } : undefined);
			mediaChunks = [];
			recorder.ondataavailable = (event: BlobEvent) => {
				if (event.data.size > 0) mediaChunks.push(event.data);
			};
			mediaStream = stream;
			mediaRecorder = recorder;
			recorder.start();
			recording = true;
		} catch {
			alert($t('voiceMemo.microphoneError'));
		}
	}

	function stopDictation() {
		if (recognition) {
			recognition.stop();
			return;
		}
		void (async () => {
			const recorder = mediaRecorder;
			const stream = mediaStream;
			mediaRecorder = null;
			mediaStream = null;
			recording = false;
			if (!recorder) return;

			const blob = await new Promise<Blob>((resolve, reject) => {
				recorder.onstop = () =>
					resolve(new Blob(mediaChunks, { type: recorder.mimeType || 'audio/webm' }));
				try {
					if (recorder.state !== 'inactive') recorder.stop();
					else resolve(new Blob([], { type: recorder.mimeType || 'audio/webm' }));
				} catch (err) {
					reject(err);
				}
			});
			stream?.getTracks().forEach((track) => track.stop());
			mediaChunks = [];
			transcribing = true;
			if (!blob.size) {
				transcribing = false;
				return;
			}

			const form = new FormData();
			form.append(
				'file',
				blob,
				`dictation.${(recorder.mimeType || '').includes('mp4') ? 'm4a' : 'webm'}`
			);
			try {
				const res = await fetch('/api/audio/transcribe', { method: 'POST', body: form });
				if (!res.ok) {
					let detail = `${res.status}`;
					try {
						const data = await res.json();
						detail = (data?.detail as string) || (data?.error as string) || detail;
					} catch {}
					throw new Error(detail);
				}
				const data = await res.json();
				const text = ((data?.text as string) || '').trim();
				if (text) ontext(text);
			} catch (err: any) {
				toast.error(`${$t('chat.voiceProviderSttFailed')}${err?.message ? ` ${err.message}` : ''}`);
			} finally {
				transcribing = false;
			}
		})();
	}

	function toggle() {
		if (transcribing) return;
		if (recording) {
			stopDictation();
			return;
		}
		void startDictation();
	}
</script>

<button
	type="button"
	class="flex items-center justify-center rounded-full p-1 transition-colors duration-100
		{active
		? 'bg-black text-white dark:bg-white dark:text-black'
		: 'text-gray-400 dark:text-gray-500 hover:text-gray-600 dark:hover:text-gray-400 hover:bg-gray-50 dark:hover:bg-white/5'}"
	onclick={toggle}
>
	<svg
		class="size-4"
		viewBox="0 0 24 24"
		fill="none"
		stroke="currentColor"
		stroke-width="1.75"
		stroke-linecap="round"
		stroke-linejoin="round"
	>
		<rect x="9" y="2" width="6" height="12" rx="3" fill={active ? 'currentColor' : 'none'} />
		<path d="M5 10a7 7 0 0 0 14 0" />
		<line x1="12" y1="19" x2="12" y2="22" />
		<line x1="8" y1="22" x2="16" y2="22" />
	</svg>
</button>
