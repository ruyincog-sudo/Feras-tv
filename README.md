<script>
  window.onTvKey = function (code) {
    const dlg = document.getElementById('dlg');
    if (code === 85) { // KEYCODE_MEDIA_PLAY_PAUSE
      const v = document.querySelector('video');
      if (v) v.paused ? v.play().catch(() => {}) : v.pause();
    }
    if ((code === 23 || code === 66) && dlg && dlg.open) {
      const active = document.activeElement;
      if (active && typeof active.click === 'function') active.click();
    }
  };

  window.onPairUrlUpdated = function (url) {
    renderPairQr(url || '');
  };

  function getPairUrl() {
    if (window.TV && typeof window.TV.pairUrl === 'function') {
      return window.TV.pairUrl() || '';
    }
    return '';
  }
</script>
