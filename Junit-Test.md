Welcome to the UnitTest wiki!


**1) How to Mock final, private, static or native methods.** 
By using PowerMock @PrepareForTest(DatabaseReader.class) , we can mock the final,static,private methods. By using EasyMock, Mockito we can't be able to mock the above type methods. 

````java

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.fail;
import static org.mockito.Mockito.when;
import static org.powermock.api.mockito.PowerMockito.mockStatic;
import static org.powermock.api.mockito.PowerMockito.verifyStatic;

import java.sql.SQLException;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.powermock.core.classloader.annotations.PrepareForTest;
import org.powermock.modules.junit4.PowerMockRunner;

@RunWith(PowerMockRunner.class)
@PrepareForTest(DatabaseReader.class)
public class DatabaseReaderTest {

    @Test
    public void testGetById() {
        int inputId = 1;
        String returnValue = "JavaCodeGeeks";

        mockStatic(DatabaseReader.class);

        try {
            when(DatabaseReader.getById(inputId))
                .thenReturn(returnValue);

            String actual = DatabaseReader.getById(inputId);
            
            verifyStatic();
            assertEquals(returnValue, actual);
        } catch (SQLException e) {
            fail("No exception should be thrown.");
        }
    }
    
}

````

Another Example:

````Java

@Test
public void
givenRequestWithNoAcceptHeader_whenRequestIsExecuted_thenDefaultResponseContentTypeIsJson()
  throws ClientProtocolException, IOException {
  
   // Given
   String jsonMimeType = "application/json";
   HttpUriRequest request = new HttpGet( "https://api.github.com/users/eugenp" );
 
   // When
   HttpResponse response = HttpClientBuilder.create().build().execute( request );
 
   // Then
   String mimeType = ContentType.getOrDefault(response.getEntity()).getMimeType();
   assertEquals( jsonMimeType, mimeType );
}

````

Another Example:

````Java
@Test
public void
  givenUserExists_whenUserInformationIsRetrieved_thenRetrievedResourceIsCorrect()
  throws ClientProtocolException, IOException {
  
    // Given
    HttpUriRequest request = new HttpGet( "https://api.github.com/users/eugenp" );
 
    // When
    HttpResponse response = HttpClientBuilder.create().build().execute( request );
 
    // Then
    GitHubUser resource = RetrieveUtil.retrieveResourceFromResponse(
      response, GitHubUser.class);
    assertThat( "eugenp", Matchers.is( resource.getLogin() ) );
}

````
