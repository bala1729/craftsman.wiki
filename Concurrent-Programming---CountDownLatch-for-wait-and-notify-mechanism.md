CountDownLatch in java 5 is a concurrency primitive that simplifies the task of notify a parent thread that processing is complete. Earlier this could be achieved with wait and notify but required a lot of code and careful programming. With CountDownLatch this has been made simple.

Lets take a real world example to see how CountDownLatch can be used.

In multiplayer game programming, you could imagine each player to be ready once they have setup their preferences, avatars, shortcuts etc. In the java world each player could be thought of as a thread that is running, grabs inputs from the users and initializes the player attributes. So a thread can be kick started for each player to get this stuff done. The main game starts as soon as all the players are ready, that is they are done with their setup.

Let us see how this can be coded.

public class NeedForSpeedGame {

	private int numberOfPlayers;
	private CountDownLatch latch;
	
	public NeedForSpeedGame(int playerCount) {
		numberOfPlayers = playerCount;
		latch = new CountDownLatch(playerCount);
	}
	
	public static void main(String[] args) {
		
		// Get the number of Players and initialize attribute numberOfPlayers
		int players = 5;
		NeedForSpeedGame game = new NeedForSpeedGame(players);
		
		game.initializeAndStartGame();
	}
	
	public void initializeAndStartGame() {
		initializeGame();
		System.out.println("Game and players are being initialized");
		try {
			latch.await();
			System.out.println("All players are now initialized");
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		startGame();
	}
	
	public void initializeGame() {
		for (int id = 0 ; id < numberOfPlayers ; id++) {
			Thread playerThread = new Thread(new Player(id, latch));
			playerThread.start();
		}
	}
	
	public void startGame() {
		System.out.println("Ready to start game");
		// start playing the game now
	}
}

Player class looks like this

public class Player implements Runnable {

	private int id;
	private String name;
	private String[] preferences;
	private CountDownLatch latch;
	
	public Player(int id, CountDownLatch latch) {
		this.id = id;
		this.latch = latch;
	}

	public int getId() {
		return id;
	}

	public void setId(int id) {
		this.id = id;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public String[] getPreferences() {
		return preferences;
	}

	public void setPreferences(String[] preferences) {
		this.preferences = preferences;
	}

	public CountDownLatch getLatch() {
		return latch;
	}

	public void setLatch(CountDownLatch latch) {
		this.latch = latch;
	}
	
	public void run() {
		initializePlayer();
	}
	
	public void initializePlayer() {
		try {
			Thread.sleep(1000);
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		System.out.println(String.format("Player %s initalized", id));
		latch.countDown();
	}
	
}

The output when run :

Game and players are being initialized
Player 0 initalized
Player 1 initalized
Player 2 initalized
Player 4 initalized
Player 3 initalized
All players are now initialized
Ready to start game

As you can observe the main game was waiting to start until the players were done with initializing their preferences and shortcuts for the game.

This can be used in situations where the main thread has to wait until the other threads on which it is dependent on complete. For another example it could be used in an application whose main thread processes requests from the user and this main thread is dependent on a service to be up and running, also part of the same application.

Also see : CyclicBarrier in java.util.concurrent