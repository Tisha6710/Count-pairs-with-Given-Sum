# Count-pairs-with-Given-Sum
package Array;
import java.util.*;

public class NoOfPairs {
    static int pairSum(int[] arr, int target) {
        int n = arr.length;
        int ans = 0;
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (arr[i] + arr[j] == target) {
                    ans++;
                }
            }
        }
        return ans; // yaha ans return karna hai
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.println("Enter size of array:");
        int n = sc.nextInt(); // pehle n lena h
        int[] arr = new int[n];

        System.out.println("Enter " + n + " elements:");
        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        System.out.println("Enter target Sum:");
        int target = sc.nextInt();

        System.out.println("Number of pairs: " + NoOfPairs.pairSum(arr, target));
    }
}
