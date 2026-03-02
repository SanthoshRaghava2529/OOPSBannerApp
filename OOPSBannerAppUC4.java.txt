public class OOPSBannerApp {
    public static void main(String[] args) {

        for (String[] row : new String[][] {
            {" ***** ", " ***** ", " ****** ", " ***** "},
            {"**   **", "**   **", "**   **", "**     "},
            {"**   **", "**   **", "**   **", "**     "},
            {"**   **", "**   **", "****** ", " ***** "},
            {"**   **", "**   **", "**     ", "     **"},
            {"**   **", "**   **", "**     ", "     **"},
            {" ***** ", " ***** ", "**     ", " ***** "}
        }) {
            System.out.println(String.join("  ", row));
        }
    }
}