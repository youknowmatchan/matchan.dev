<script>
  import { onMount } from 'svelte';

  let { timeZone = 'Asia/Bangkok' } = $props();
  let time = $state('');

  const update = () => {
    time = new Date().toLocaleTimeString('en-GB', {
      timeZone,
      hour: '2-digit',
      minute: '2-digit',
      second: '2-digit',
      hour12: false
    });
  };

  onMount(() => {
    update();
    const id = setInterval(update, 1000);
    return () => clearInterval(id);
  });
</script>

<span class="inline whitespace-nowrap font-bold">{time}</span>
