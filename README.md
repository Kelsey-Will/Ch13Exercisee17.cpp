#include <iostream>
#include <vector>
#include <random>
#include <stdexcept>
using namespace std;

int main() {
    // Ask user for threshold range
    double low, high;
    cout << "Enter lower bound for exception range: ";
    cin >> low;
    cout << "Enter upper bound for exception range: ";
    cin >> high;

    // RNG setup
    random_device rd;
    mt19937 gen(rd());
    uniform_real_distribution<> dist(10.0, 100.0);

    vector<double> numbers;

    try {
        for (int i = 0; i < 25; i++) {
            double num = dist(gen);
            numbers.push_back(num);

            // Exception condition: user-defined range
            if (num >= low && num <= high) {
                throw runtime_error("Number in user-defined restricted range.");
            }
        }

        cout << "Generated numbers:\n";
        for (double n : numbers) {
            cout << n << " ";
        }
        cout << endl;

    } catch (const runtime_error& e) {
        cerr << "Exception caught: " << e.what() << endl;
    }

    return 0;
}
