<h1 align="center">🍋 Testing Strategy 🍋</h1> 

## Unit Testing [![codecov](https://codecov.io/gh/mirianfonkam/LittleLemon/graph/badge.svg?token=TMS5PJIL87)](https://codecov.io/gh/mirianfonkam/LittleLemon)

The goal of the unit tests is reach as close as possible to 100% mark coverage of data layer, domain layer and ViewModel in the presentation layer. The tools used for unit testing are JUnit, [Mockk](https://github.com/mockk/mockk), as well as, the [Ktor MockEngine](https://ktor.io/docs/client-testing.html#test-client) for the [MenuServiceTest](https://github.com/mirianfonkam/LittleLemon/blob/main/app/src/test/java/com/mdevor/littlelemon/data/service/MenuServiceTest.kt). The test package structure mirrors the production code package structure.

<p align="center">
  <img src="https://codecov.io/gh/mirianfonkam/LittleLemon/graphs/sunburst.svg?token=TMS5PJIL87" width="300" alt="Codecov Sunburst" />
</p>

[Kotlin Kover](https://github.com/Kotlin/kotlinx-kover), [Codecov](https://about.codecov.io/) and [GitHub Actions](https://github.com/actions) were utilized for code coverage reporting. The projects full coverage report is available [here](https://app.codecov.io/gh/mirianfonkam/LittleLemon).

## UI Testing

### Unit testing UI
Given the assumption that all business logic and state changes are fully covered by unit tests, the goal of functional UI test is to ensure that the composable processes the `uiState` correctly and that the UI interaction leads to an invoked `viewActions` that will be processed by the viewModel. 

#### Sample test of `uiState`

```kotlin
@Test
fun whenSearchQueryIsEmpty_thenAssertSearchPlaceholderIsVisible() {
    // GIVEN
    val emptySearchQuery = ""

    // WHEN
    composeTestRule.setContent {
        LittleLemonTheme {
            HomeScreenContent(
                viewState = HomeUiState(
                    searchQuery = emptySearchQuery
                ),
                viewAction = mockViewActionMock
            )
         }
    }

    // THEN
    composeTestRule.onNodeWithText("Search").assertIsDisplayed()
}
```

#### Sample test of `uiAction`

```kotlin
@Test
fun whenLogoutButtonClicked_thenAssertClickLogoutButtonAction() {
    // GIVEN
    composeTestRule.setContent {
        LittleLemonTheme {
            ProfileScreenContent(
                viewState = ProfileUiState(),
                viewAction = mockViewActionMock
            )
        }
    }

    // WHEN
    composeTestRule.onNodeWithText("Log out").performClick()

    // THEN
    verify(exactly = 1) { mockViewActionMock(ProfileUiAction.ClickLogoutButton) }
}
```

#### Sample test of `vmEvent` and navigation


Navigation between screens and `vmEvent` are tested with the `TestNavHostController`: 

```kotlin
@Test
fun givenNavigatedToProfile_whenClickBackButton_thenAssertRouteIsHomeScreen() {
    // GIVEN
    setupLittleLemonNavHost(
        navigationViewState = StartNavigationUiState(
            startDestination = LittleLemonDestination.HOME
        )
    )
    composeTestRule.onNodeWithContentDescription("Navigate to profile")
        .performClick()

    // WHEN
    composeTestRule.onNodeWithContentDescription("Back button").performClick()

    // THEN
    composeTestRule.waitUntilExactlyOneExists(hasText("Little Lemon"))
    assertEquals(
        navController.currentBackStackEntry?.destination?.route,
        LittleLemonDestination.HOME.route
    )
}
```

The stateless content composables help us architect focused and fast screen tests. 

### Integration Testing with Maestro UI (In progress)

For screen black-box testing the framework chosen was [Maestro](https://github.com/mobile-dev-inc/maestro). This automation is a work-in-progress and can be referenced in the [uiautomation](https://github.com/mirianfonkam/LittleLemon/tree/main/uiautomation) folder. 

## References
* [Breens Robert - Unit Testing Navigation 🧭 In Jetpack Compose](https://www.youtube.com/watch?v=ThVzTZVKXLY)
* [Compose Testing Cheetsheet](https://developer.android.com/develop/ui/compose/testing/testing-cheatsheet)