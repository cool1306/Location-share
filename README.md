navigator.geolocation.getCurrentPosition(async (position) => {
  await fetch("/save-location", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      latitude: position.coords.latitude,
      longitude: position.coords.longitude,
      accuracy: position.coords.accuracy
    })
  });

  alert("Location shared successfully.");
});