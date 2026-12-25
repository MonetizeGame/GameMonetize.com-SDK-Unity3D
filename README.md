<img src="https://avatars1.githubusercontent.com/u/54474115?s=460&v=4" width="100" alt="" data-canonical-src="https://avatars1.githubusercontent.com/u/54474115?s=460&v=4">  &nbsp;&nbsp;
<img src="https://gamemonetize.com/images/unity3d-logo.png" width="100" alt="" data-canonical-src="https://gamemonetize.com/images/unity3d-logo.png">

</br>📌 DOWNLOAD CODE protection against game stealing: </br>
➡️ <a href="https://drive.google.com/file/d/1kG-pJlUNAvGdBVVD_fYj71d0Nh-VB6zI/view">Download Here SiteLock.cs</a></br>

# GameMonetize.com-SDK WebGL Unity
This repository contains the GameMonetize.com SDK for WebGL Unity3D games. This allows you to display advertisements in the games published within the GameMonetize.com network. https://GameMonetize.com

# STEP 1:
<p>Download the latest plugin (v7, with rewarded ads): <a href="https://github.com/MonetizeGame/GameMonetize.com-SDK-Unity3D/releases/latest">https://github.com/MonetizeGame/GameMonetize.com-SDK-Unity3D/releases/latest</a></p>

<p><img src="https://gamemonetize.com/images/unity3d/unity1.png"  width="800" alt=""></p>

# STEP 2:
Drag the prefab "GameMonetize" into your scene. 

# STEP 3:
Copy your GAME_ID in your GameMonetize developer's control panel (in the Game Management > My games > Our game), at https://gamemonetize.com/account/

# STEP 4:
Open the prefab and replace the GAME_ID values with your own keys. 
<p><img src="https://gamemonetize.com/images/unity3d/unity2.png"  width="800" alt=""></p>

# STEP 5:
Use GameMonetize.Instance.ShowAd() to show an advertisement. 

# STEP 6:
Make use of the events GameMonetize.OnResumeGame and GameMonetize.OnPauseGame for resuming/pausing your game in between ads.

# SETUP Button (More Games):
<p><img src="https://gamemonetize.com/images/unity3d/new1.png"  width="800" alt=""></p>
<p><img src="https://gamemonetize.com/images/unity3d/new2.png"  width="800" alt=""></p>
<p><img src="https://gamemonetize.com/images/unity3d/new3.png"  width="800" alt=""></p>

# Example:
<pre>public class ExampleClass: MonoBehaviour {
	void Awake()
	{
	  GameMonetize.OnResumeGame += ResumeGame;
	  GameMonetize.OnPauseGame += PauseGame;
	}
	
	void OnDestroy()
	{
	  GameMonetize.OnResumeGame -= ResumeGame;
	  GameMonetize.OnPauseGame -= PauseGame;
	}

	public void ResumeGame()
	{
	  // RESUME MY GAME
	}

	public void PauseGame()
	{
	  // PAUSE MY GAME
	}

	public void ShowAd()
	{
	  GameMonetize.Instance.ShowAd();	
	}
}</pre>

# Rewarded ads
The GameMonetize SDK now has rewarded ads: the player chooses to watch a video ad for a reward (coins, an extra life, a hint), and the reward is given only when the ad was watched to the end.
Rewarded ads are in the plugin since v7 ([download](https://github.com/MonetizeGame/GameMonetize.com-SDK-Unity3D/releases/latest)). Import v7 over v6: the files update in place.
- `GameMonetize.Instance.ShowRewardedAd()`: call it from the player's button click. Rewarded ads only start from a player's click or tap.
- `GameMonetize.OnRewardedGranted`: the player watched the whole ad. Give the reward here.
- `GameMonetize.OnRewardedSkipped(string reason)`: no reward. The reason is `skipped`, `no_ad`, `timeout`, `no_click`, `limit`, `busy`, `bot`, `not_ready` or `disabled`.
- `GameMonetize.Instance.IsRewardedReady()`: show your reward button only when it is true.

<pre>public class RewardExample: MonoBehaviour {
	public GameObject rewardButton;
	int coins;

	void Awake()
	{
	  GameMonetize.OnRewardedGranted += GiveReward;
	  GameMonetize.OnRewardedSkipped += NoReward;
	}

	void OnDestroy()
	{
	  GameMonetize.OnRewardedGranted -= GiveReward;
	  GameMonetize.OnRewardedSkipped -= NoReward;
	}

	void Update()
	{
	  rewardButton.SetActive(GameMonetize.Instance.IsRewardedReady());
	}

	public void OnRewardButtonClick()
	{
	  GameMonetize.Instance.ShowRewardedAd();
	}

	void GiveReward() { coins += 100; }
	void NoReward(string reason) { Debug.Log("No reward: " + reason); }
}</pre>

The game pauses and resumes with OnPauseGame / OnResumeGame as with every ad. Up to 20 rewarded ads per player per hour.

# FAQ
<h2>How to upload a game files?</h2>
<p><b>Answer</b>: When your game is ready to upload, you need to compress all game files to .ZIP file - Root folder of .ZIP file must include index.html and game files</p>
<h2><b>Implementation self-hosted games.</b></h2>
<p>In the case where a developer wants to self-host their game, please contact us on at: info@gamemonetize.com</p>


# Protect your WebGL games from theft (recommended)
<h2>How to protect my games?</h2>
<p><b>Answer:</b> Together with our awesome developers, we have developed a script that will help you protect your games from theft of your Unity WebGL games.</b></h2>
<p><a href="https://drive.google.com/file/d/1kG-pJlUNAvGdBVVD_fYj71d0Nh-VB6zI/view">Please DOWNLOAD HERE a file SiteLock.cs</a> and attach this file to your Unity game, for any help or questions please contact us on at: info@gamemonetize.com</p>
<p><b>CREDITS TO:</b> <a href="https://gamemonetize.com/games?company=BestCrazyGames#games">BestCrazyGames M3ntoL (https://bestcrazygames.com)</a></p>


# Support:
If you have any technical questions or comments, please email us at:
info@gamemonetize.com

Or simply check documentation on:
https://gamemonetize.com/sdk
