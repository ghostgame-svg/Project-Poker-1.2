#include <iostream>
#include <vector>
#include <string>
#include <algorithm>
#include <cstdlib>
#include <ctime>
#include <limits>

struct Card {
    std::string suit;
    std::string rank;
    int value;
};

struct Player {
    std::string name;
    std::vector<Card> hand;
    int score = 0;
};

const std::string SUITS[] = { "Spade", "Heart", "Diamond", "Club" };
const std::string RANKS[] = { "2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K", "A" };
const int VALUES[] = { 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14 };

std::string evaluateHand(const std::vector<Card>& hand) {
    bool isFlush = true;
    for (size_t i = 1; i < hand.size(); ++i) {
        if (hand[i].suit != hand[0].suit) {
            isFlush = false;
            break;
        }
    }
    if (isFlush) return "Flush";

    int pairs = 0;
    for (size_t i = 0; i < hand.size(); ++i) {
        for (size_t j = i + 1; j < hand.size(); ++j) {
            if (hand[i].rank == hand[j].rank) {
                pairs++;
            }
        }
    }

    if (pairs == 1) return "One Pair";
    if (pairs == 2) return "Two Pair";
    if (pairs >= 3) return "Three of a Kind (or better)";

    return "High Card (Nothing)";
}

// Helper to push previous player's cards off-screen
void clearScreen() {
    std::cout << std::string(40, '\n');
}

int main() {
    std::srand(static_cast<unsigned int>(std::time(0)));

    std::cout << "========================================\n";
    std::cout << "🃏 Multiplayer Poker Guessing Game! 🃏\n";
    std::cout << "========================================\n";

    int numPlayers;
    std::cout << "Enter number of players (2-6): ";
    if (!(std::cin >> numPlayers) || numPlayers < 2 || numPlayers > 6) {
        std::cout << "❌ Invalid number of players. Exiting.\n";
        return 1;
    }

    // Create players
    std::vector<Player> players(numPlayers);
    for (int i = 0; i < numPlayers; ++i) {
        std::cout << "Enter name for Player " << (i + 1) << ": ";
        std::cin >> players[i].name;
    }

    // 1. Build and shuffle a single 52-card deck
    std::vector<Card> deck;
    for (int s = 0; s < 4; ++s) {
        for (int r = 0; r < 13; ++r) {
            deck.push_back({ SUITS[s], RANKS[r], VALUES[r] });
        }
    }

    for (size_t i = 0; i < deck.size(); ++i) {
        size_t j = i + std::rand() % (deck.size() - i);
        std::swap(deck[i], deck[j]);
    }

    // 2. Deal 5 unique cards to each player from the top of the deck
    int cardIndex = 0;
    for (int p = 0; p < numPlayers; ++p) {
        for (int c = 0; c < 5; ++c) {
            players[p].hand.push_back(deck[cardIndex++]);
        }
    }

    // 3. Play each player's turn
    for (int p = 0; p < numPlayers; ++p) {
        clearScreen();
        std::cout << "Pass the device to " << players[p].name << "!\n";
        std::cout << "Press Enter when you are ready to see your cards...";
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        std::cin.get();

        std::string correctHandType = evaluateHand(players[p].hand);

        std::cout << "\n========================================\n";
        std::cout << players[p].name << "'s 5-card hand:\n\n   ";
        for (const auto& card : players[p].hand) {
            std::cout << "[" << card.rank << card.suit << "] ";
        }
        std::cout << "\n\n========================================\n";
        std::cout << "What is the highest rank of this hand?\n";
        std::cout << "1. High Card (Nothing)\n";
        std::cout << "2. One Pair\n";
        std::cout << "3. Two Pair\n";
        std::cout << "4. Three of a Kind (or better)\n";
        std::cout << "5. Flush\n";
        std::cout << "----------------------------------------\n";

        int userChoice;
        std::cout << "Enter your guess (1-5): ";
        while (!(std::cin >> userChoice) || userChoice < 1 || userChoice > 5) {
            std::cout << "❌ Invalid input. Enter a number 1-5: ";
            std::cin.clear();
            std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        }

        std::string userGuessStr;
        switch (userChoice) {
            case 1: userGuessStr = "High Card (Nothing)"; break;
            case 2: userGuessStr = "One Pair"; break;
            case 3: userGuessStr = "Two Pair"; break;
            case 4: userGuessStr = "Three of a Kind (or better)"; break;
            case 5: userGuessStr = "Flush"; break;
        }

        if (userGuessStr == correctHandType) {
            std::cout << "\n🎉 Correct! +1 Point!\n";
            players[p].score++;
        } else {
            std::cout << "\n❌ Wrong! Your hand was actually: " << correctHandType << "\n";
        }

        std::cout << "\nPress Enter to end your turn...";
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        std::cin.get();
    }

    // 4. Final Scoreboard
    clearScreen();
    std::cout << "========================================\n";
    std::cout << "🏆 FINAL SCORES 🏆\n";
    std::cout << "========================================\n";
    for (const auto& player : players) {
        std::cout << player.name << ": " << player.score << " point(s)\n";
    }

    return 0;
}
